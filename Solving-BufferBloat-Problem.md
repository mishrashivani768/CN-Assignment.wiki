Now that we understand BufferBloat problem we'll look into the ways we can solve it.

The main problem was trying to attain zero packet loss. Hating packet loss enough to want to stamp it out completely is actually a bad mental habit. Unlike real cars on real highways, the Internet’s foundational TCP/IP protocol is designed to respond to crashes by resending an identical copy when a packet sent is not acknowledged. In fact, the Internet’s normal mechanisms for avoiding congestion rely on the occasional packet loss to trigger them. Thus, the perfect is the enemy of the good; **some packet loss is essential**.

There are three ways we can solve:

First, we can pay attention! Bufferbloat is easy to test for once you know how to spot it. 

Second, we can decrease unmanaged buffer sizes. This cuts the delay due to buffering and decreases the clumping effect on the traffic. It can increase packet loss, but that problem is coped with pretty well by the Internet’s normal congestion-avoidance methods. As long as packet losses remain unusual events (below the levels produced by bufferbloat cascades), resends will happen as needed and the data will get through.

Third, we can use smarter rules than FIFO for when and by how much a buffer should try to empty itself. That is, we need buffer-management rules that we can expect to statistically smooth network traffic rather than clumpifying it. The reasons smarter rules have not been universally deployed already are mainly historical; now, this can and should be fixed.

Once we understand BufferBloat Problem it's easy to solve but there are a few difficulties we might face.<br>
We don’t yet know how to write good buffer-management rules for networks with variable bandwidth. <br>
Lots of devices and device drivers need to get debloated, their fixes tested, and the manufacturers convinced field upgrades are worthwhile. This is going to take some time.<br>
A lot of devices (especially consumer-grade routers, but also wireless access points, switches, DSLAMs, and cable modems) are difficult enough to upgrade firmware on that they will need to be replaced. 