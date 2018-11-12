Before discussing PIE let's know the reason behind its existence. The PIE came into existence due to the bufferbloat problem.

## What is BufferBloat problem?

Definition: Bufferbloat is the undesirable latency that comes from a router or other network equipment buffering too much data.

Let's understand bufferbloat problem through a simple example.

Imagine vehicles travelling down an imaginary road. They’re trying to get from one end to the other as fast as possible, so they travel nearly bumper to bumper at the road’s highest safe speed.

Here,<br>

Vehicles: Internet packets<br>
Road: Network link <br>
Bandwidth: Total amount of stuff the cars can carry from one end to the other per second <br>
Latency: Amount of time a given car takes to get from one end to the other<br>

One of the problems road networks have to cope with is traffic congestion. If too many cars try to use the road at once, bad things happen. One of those bad things is cars running off the road and crashing. The Internet analogue of this is called **packet loss**. We want to hold it to a minimum - however, we do not want to eliminate it entirely.

There’s an easy way to attack a road congestion problem. That’s to interrupt the road with a parking lot.

You drive in, a traffic cop at the exit tells you when you can leave, and then you drive out. If there’s nobody using the parking lot, you can just zip right through.

But, as the parking lot fills the cop at the exit becomes ever more necessary.

He has to control the timing and rate by which vehicles exit the parking lot, so he can hold the number of vehicles in the road downstream of the lot at sane levels. He looks at the upstream road he’s protecting occasionally, to make sure he’s not causing problems here.

We only have one cop managing the lot in this case, so the other thing that has to be true is that the lot doesn’t exceed its maximum capacity. That is, cars leave often enough relative to the speed at which they come in that there’s always space in the lot for incoming cars.

The Internet analogue of our parking lot is a **packet buffer**. People who build network hardware and software have been raised up to hate losing packets the same way highway engineers hate auto crashes. So they put lots of huge buffers everywhere on the network.

In network jargon, this optimizes for bandwidth. That is, it maximizes the amount of stuff you can bulk-ship through the network in constant time. The problem is that it does horrible things to latency. To see why let’s go back to our cars in the parking lot.

It’s rush hour now, and vehicles of all types enter the parking lot, faster than they can exit. Emergency vehicles, cars, vans, food trucks, all pile up in the order they arrived. (This is called FIFO - first IN, First Out order).

Our bufferbloated parking lot is so big that our cop can’t see from one end to the other. He can’t see what vehicles are important, and which ones are not.

Our poor traffic cop overloads - he’s so busy sorting out the traffic jam in front of him, he can’t look upstream anymore, either. He gets distracted by the mess in front of him; people start driving over the berm, smooth traffic flows become clumpy, and the highway he’s trying to manage gets overloaded.

When this happens to the Internet, the parking lot - the buffer - adds latency to the connection. Packets get large time delays, just like you would when stuck in a real-world traffic jam. Smooth network traffic turns into a herky-jerky stuttering thing; cars try to find alternate routes and often fail.

A constantly spaced string of vehicles coming in tends to turn into a series of clumps coming out, with the size of each clump controlled by the width of the exit from the parking lot. This is a problem because car clumps tend to cause car crashes.

Performance becomes worse than if the buffer weren’t there at all. And - this is an important point - the larger (more bloated) the buffer is, the worse the problems are.




