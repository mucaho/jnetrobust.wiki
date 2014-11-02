You can choose between two ways of using JNetRobust:
* [`ProtocolHost`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-samples/src/main/java/com/github/mucaho/jnetrobust/example/ProtocolHost.java) abstracts away much of the protocol's functionality with a default configuration, and sets-up a [`DatagramChannel`](http://docs.oracle.com/javase/7/docs/api/java/nio/channels/DatagramChannel.html) for sending/receiving data, as well as a [`Kryo`](https://github.com/EsotericSoftware/kryo) instance for serialization.   
This is the preferred way to get your feet wet and be introduced to the protocol.
* If you need more flexibility, you can configure a [`Protocol`](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/com/github/mucaho/jnetrobust/Protocol.java) instance instead and manage network communication & serialization yourself.

**That's it!**    
The rest of API relevant classes are used in constructing a `Protocol` instance; these are located in the [`jnetrobust` root package](https://github.com/mucaho/jnetrobust/blob/master/jnetrobust-core/src/main/java/com/github/mucaho/jnetrobust).   
The subpackages are not part of the public API and should not concern you, unless you intend to improve jnetrobust.

The following diagram illustrates a typical workflow when using `Protocol`:

<p alt="API Overview" align="center">
  <img src="https://raw.githubusercontent.com/mucaho/jnetrobust/gh-pages/images/JNetRobust_API.png"/>
</p>