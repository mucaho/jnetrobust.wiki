# Disclaimer
The protocol is based on Glenn Fiedler's [excellent article](http://gafferongames.com/networking-for-game-programmers/reliability-and-flow-control/) about building [reliability](http://en.wikipedia.org/wiki/Reliability_%28computer_networking%29) & [congestion-control](http://en.wikipedia.org/wiki/Network_congestion#Congestion_control) on top of UDP.    
However, I have modified/extended the proposed concepts, so that the protocol itself handles retransmission of data, as well as unique ordering of data across multiple (re)transmissions.   
The protocol applies congestion control only when retransmitting data. It does not apply congestion control when sending new data, as the application pushes the data to the protocol when it desires. (In future protocol should inform application about congested state).

# [Protocol Data Unit](http://en.wikipedia.org/wiki/Protocol_data_unit)

The PDU is represented by the [`Packet`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/com/github/mucaho/jnetrobust/controller/Packet.java) class in the API, which contains both the **protocol-control information** and the **user data**.   
Specifically, a `Packet` consists of a `transmissionAck` field, a `precedingTransmissionAcks` field and `0 <= n <= 255` [`Metadata`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/com/github/mucaho/jnetrobust/control/Metadata.java)s. Each `Metadata` consists of a `dataId` field, its **newest** `transmissionId` field and the actual **user data**.
The following figure illustrates this:
<p alt="protocol data unit" align="center">
  <img src="https://raw.githubusercontent.com/mucaho/jnetrobust/gh-pages/images/PDU.png"/>
</p>
The packet's size is exactly 11 bytes when transmitting one user data. UDP's packet size is 8 bytes; TCP's packet size is 20 bytes at least. That means when transmitted over UDP, the protocol's packet total size is 19 bytes, which is better than TCP. However, both TCP and this protocol require more space once retransmits are occurring.

# Protocol
The protocol maintains an **internal state** that is updated on sending/receiving data. This state consists of:
* `dataId` & collection of **received datas** with their `dataId`s
* `transmissionId` & collection of **sent datas** with all of their `transmissionId`s
* `transmissionAck` & `precedingTransmissionAcks`

## Sending
1. The application passes the user-data to the protocol.
2. In case of sending new user-data, the data is wrapped inside a new `MetaData`. In case of retransmits, we already have a `MetaData` instance.
3. Each time new metadata is sent, it receives an unique id, the `dataId`. The protocols `dataId` is afterwords incremented by one, giving the next new metadata another unique id. If old metadata (read: metadata to-be-retransmitted) is sent, its `dataId` is not changed.
4. Next both new & old metadatas receive an additional `transmissionId` field. The protocols `transmissionId` is afterwards incremented by one, giving the next metadata a new transmission id. New metadata will only have one `transmissionId`, while old metadata will have multiple `transmissionId`s.
5. All metadatas that are send are persisted in an appropriate data structure that keeps track of all their `transmissionIds`. If the data structure is full, the oldest metadata is discarded.
6. All metadatas that are being sent/retransmitted are wrapped into a `Packet`.
7. The packet's `transmissionAck` & `precedingTransmissionAcks` are set according to the 33 newest `transmissionId`s that were received in incoming metadatas.
8. The packet is sent.

## Receiving
1. The packet is received
2. The packet's `transmissionAck` & `precedingTransmissionAcks` fields are examined. They point to the `transmissionId`s of metadatas that were received at the other end, thus these acknowledged metadatas are removed from the collection of sent metadatas.
3. The metadatas are unwrapped from the packet.
4. Each matadata is examined. 
5. The metadata's `transmissionId` is used to update the `transmissionAck` & `precedingTransmissionAcks` fields that will be used for the next sent packet (see step 7 of sending).
6. The metadata is added to an appropriate data structure that keeps track of received metadatas and their `dataIds`. If the data structure is full, the oldest metadata is discared. If head of the data structure points to the next expected `dataId`, the corresponding metadata is removed and the application is informed about the ordered receipt of the contained user-data.
7. The user-data is extracted from the metadata.
8. The application receives the user-data from the protocol.

## Retransmitting
Retransmission is done when either one of the following conditions trigger:

### Timeout-based retransmission
1. Every time new/old metadata is sent, its `lastTimeTouched` field is updated to the current System time.
2. Each time the application sends data through the protocol, the protocol checks for unacknowledged metadatas that have a too old `lastTimeTouched` time value.
3. These metadatas that have a too old `lastTimeTouched` time value are then queued for retransmission.

### Retransmission for unacknowledged "holes"
1. Each time the application sends data through the protocol, the set of all previously sent metadatas is looked at.
2. The protocol compares all sent, unacknowledged metadatas against the newest metadata has been sent and acknowledged successfully.
3. These unacknowledged metadatas that are much older than the newest acknowledged metadata are then queued for retransmission.

## Notes
* The `transmissionAck` represents a `transmissionId`. It indicates that the `transmissionId` was received.   
The `precedingTransmissionAcks` field is a bitset that represents `transmissionId`s that are offset by 1 to 33 from the `transmissionAck` field. Each set bit indicates that the `transmissionId` at the respective offset was received. This bitset is also known as an Ack vector.   
For more information, refer to the **Reliable Acks** chapter in the linked article.
* The word "newest" is used in this text. There is a function, when given two `dataId`s or two `transmissionId`s computes which id is "newer". As ids are only 2 bytes (shorts), we need to wrap-around values that are on the edges of the value range.   
For more information, refer to the **Handling Sequence Number Wrap-Around** chapter in the linked article.
* In the retransmission section, the term "too old `lastTimeTouched` time value" is used. This is the retransmission time-out, which is implemented based on [TCPs RTO RFC 6298](http://tools.ietf.org/html/rfc6298). Note that more aggressive values are used for the `K` and `G` parameters. However, instead of exponential backoff, a linear backoff retransmission timeout is used. Furthermore, the minimum RTO is set to 200ms. These modifications are proposed in ["Petlund, A., Beskow, P., Pedersen, J. et al. Improving SCTP retransmission delays for time-dependent thin streams"](https://link.springer.com/article/10.1007/s11042-009-0286-8).
* In the retransmission section, the term "much older unacknowledged metadata than the newest acknowledged metadata" is used. This is referring to the fast retransmit mechanism, which is implemented based on [TCPs SACK Loss Recovery RFC 6675](https://tools.ietf.org/html/rfc6675). However, as an additional restriction to `NDUPACK` for the fast retransmission to occur, the transmission time difference between the newest, acknowledged and older, unacknowledged data must be larger than `Math.max(G, K * RTT_VAR)`, in order to prevent spurious retransmits under fluctuating network conditions with very short send intervals.