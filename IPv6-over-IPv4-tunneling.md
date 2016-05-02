For outgoing data, IPv6 packets are encapsulated into IPv4 packets in border router. Then, these packets are sent through IPv4 to a server (tunnel broker) that does decapsulation and forwarding of IPv6 packets to the Internet.

For ingoing data, the tunnel broker is responsable of encapsulating IPv6 into IPv4, and the border router is in charge of decapsulating packets.

![IPv6 over IPv4 tunneling](http://s32.postimg.org/ve30x2qdx/Tunneling_2.jpg)

There's an implementation of 6in4 in Akaros' Plan9 (UC Berkeley), available at [Plan9's github](https://github.com/brho/plan9/blob/master/sys/src/cmd/ip/6in4.c) . The chosen tunnel broker is [Hurricane Electric Internet Service](https://www.tunnelbroker.net)