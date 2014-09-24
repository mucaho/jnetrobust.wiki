# Disclaimer
The protocol is based on Glenn Fiedler's [excellent article](http://gafferongames.com/networking-for-game-programmers/reliability-and-flow-control/) about building [reliability](http://en.wikipedia.org/wiki/Reliability_%28computer_networking%29) & [congestion-control](http://en.wikipedia.org/wiki/Network_congestion) on top of UDP.    
However, I have modified/extended the proposed concepts, so that the protocol itself handles retransmission of data, as well as unique ordering of data across multiple (re)transmissions.   
The protocol applies congestion control only when retransmitting data. It does not apply congestion control when sending new data, as the application pushes the data to the protocol when it desires. (In future protocol should inform application about congested state).

# [Protocol Data Unit](http://en.wikipedia.org/wiki/Protocol_data_unit)

The PDU is represented by the [`Packet`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/net/ddns/mucaho/jnetrobust/controller/Packet.java) class in the API, which contains both the **protocol-control information** and the **user data**.   
Specifically, a `Packet` consists of an `ack` field, a `lastAcks` field and `0 <= n <= 255` [`Metadata`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/net/ddns/mucaho/jnetrobust/control/Metadata.java)s. Each `Metadata` consists of a `dataId` field, a `transmissionId` field and the actual **user data**.
The following figure illustrates this:
<p alt="protocol data unit" align="center">
  <img src="https://raw.githubusercontent.com/mucaho/jnetrobust/gh-pages/images/PDU.png"/>
</p>
The packet's size is exactly 11 bytes when transmitting one user data. UDP's packet size is 8 bytes; TCP's packet size is 20 bytes at least. That means when transmitted over UDP, the protocol's packet total size is 19 bytes, which is better than TCP. However, both TCP and this protocol require more space once retransmits are occurring.
