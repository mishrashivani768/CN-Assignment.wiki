## Active Queue Management Technique

Active Queue Management (AQM) is one of the ways to solve the bufferbloat problem. AQM proposes to replace drop-tail queue management in order to improve network performance in terms of delay, link utilization, packet loss rate and system fairness. AQM enhances routers to detect and notify end-systems of impending congestion earlier, allowing responsive traffic sources to reduce their transmission rates before congested router queues overflow.

AQM algorithms like RED, CoDel, PIE etc. along with ECN have proved to improve the efficiency and accuracy of buffer management.<br>

**RED [Random Early Detection]** is implemented in a wide variety of network devices, both in hardware and software.  Unfortunately, due to the fact that RED needs careful tuning of its parameters for various network conditions, most network operators don't turn RED on.  In addition, RED is designed to control the queue length, which would affect latency implicitly.  It does not control latency directly. 

**CoDel [Controlled Delay]** deals with queueing latency to solve the bufferbloat problem by setting limits on the delay network packets experience as they pass through the buffer. It is easier to manage as compared to RED but is expensive to implement and operate especially in hardware.

**PIE [Proportional Integral controller Enhanced]** aims to keep the benefits of RED as well as CoDEl. 

