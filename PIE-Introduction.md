## Introduction

PIE (Proportional Integral controller Enhanced), combines the benefits of both RED and CoDel: easy to implement like RED while directly control latency like CoDel. Similar to RED, PIE randomly drops a packet
at the onset of the congestion. The congestion detection, however, is based on the queueing latency like CoDel instead of the queue length like conventional AQM schemes such as RED. Furthermore, PIE also uses the latency moving trends: latency increasing or decreasing, to help determine congestion levels.

## Design Goals:

 * **Low Latency Control.** Queueing latency is directly controlled instead of controlling queue length. Queue sizes change with queue draining rates and various flows’ round trip times. Delay bloat is the real issue that we need to address as it impairs real-time applications. If latency can be controlled to be small, bufferbloat is not an issue. As a matter of fact, we would allow more buffers for sporadic bursts as long as the latency is under control.

* **High Link Utilization.** We aim to achieve high link utilization. The goal of low latency shall be achieved without suffering link under-utilization or losing network efficiency. An early congestion signal could cause TCP to back off and avoid queue buildup. On the other hand, however, TCP’s rate reduction could result in link under-utilization. There is a delicate balance between achieving high link utilization and low latency.

* **Simple Implementation.** The scheme should be simple to implement and easily scalable in both hardware and software. The wide adoption of RED over a variety of network devices is a testament to the power of simple random early dropping/marking. We strive to maintain similar design simplicity.

* **Guaranteed stability and Fast Responsiveness.** The scheme should ensure system stability for various network topologies and scale well with arbitrary number streams. The system also should be agile to sudden changes in network conditions. Design parameters shall be set automatically. One only needs to set performance-related parameters such as target queue delay, not design parameters.
