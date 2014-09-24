# Disclaimer
The protocol is based on Glenn Fiedler's [excellent article](http://gafferongames.com/networking-for-game-programmers/reliability-and-flow-control/) about building [reliability](http://en.wikipedia.org/wiki/Reliability_%28computer_networking%29) & [congestion-control](http://en.wikipedia.org/wiki/Network_congestion) on top of UDP.    
However, I have modified/extended the proposed concepts, so that the protocol itself handles retransmission of data, as well as unique ordering of data across multiple (re)transmissions.   
Congestion control is only partly included in the protocol. The application pushes the data to the protocol when it desires, thus the protocol should somehow be able to inform the application about congested network conditions.

# [Protocol Data Unit](http://en.wikipedia.org/wiki/Protocol_data_unit)

The PDU is represented by the [`Packet`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/net/ddns/mucaho/jnetrobust/controller/Packet.java) class in the API, which contains both the **protocol-control information** and the **user data**.   
Specifically, a `Packet` consists of an `ack` field, a `lastAcks` field and `0 <= n <= 255` [`Metadata`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/net/ddns/mucaho/jnetrobust/control/Metadata.java)s. Each `Metadata` consists of a `dataId` field, a `transmissionId` field and the actual **user data**.
The following figure illustrates

