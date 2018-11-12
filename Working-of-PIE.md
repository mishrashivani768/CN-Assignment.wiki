## Working Scheme

![](https://www.researchgate.net/profile/Rong_Pan7/publication/261134127/figure/fig3/AS:292908193988610@1446846163686/Overview-of-the-PIE-Design-The-scheme-comprises-three-simple-components-a-random_Q320.jpg)

1. Random Dropping: Upon a packet enqueue, randomly drop the packet with a probability of PIE->drop_prob_.<br>

 Safeguard PIE to be work conserving

      if ( (PIE->qdelay_old_ < QDELAY_REF/2 && PIE->drop_prob_ < 0.2) || (queue_.byte_length() <= 2 * MEAN_PKTSIZE) )
                return ENQUE;
      else
         randomly drop the packet with a probability of
         PIE->drop_prob_.
Here, <br>
qdelay_old: previous estimation of queueing delay<br>
QDELAY_REF: reference latency value

2. Drop Probability Calculation: The PIE algorithm periodically updates the drop probability based on the latency samples -- not only the current latency sample but also whether the latency is trending up or down like classical PI does. The algorithm also auto-adjusts the control parameters based on how heavy the congestion is, which is reflected in the current drop probability.  Note that the current drop probability is a direct measure of the current congestion level; there is no need to measure the arrival rate and dequeue rate mismatches.

Every T_UPDATE interval,

   *  calculate drop probability PIE->drop_prob_, and autotune it as
      follows:<br>

         `p = alpha * (current_qdelay - QDELAY_REF) +`
                `beta * (current_qdelay - PIE->qdelay_old_);<br>`

        ` if (PIE->drop_prob_ < 0.000001) {`
             `p /= 2048;`<br>
         `} else if (PIE->drop_prob_ < 0.00001) {`
             `p /= 512;`<br>
         `} else if (PIE->drop_prob_ < 0.0001) {`
             `p /= 128;`<br>
         `} else if (PIE->drop_prob_ < 0.001) {`
             `p /= 32;`<br>
         `} else if (PIE->drop_prob_ < 0.01) {`
             `p /= 8;`<br>
         `} else if (PIE->drop_prob_ < 0.1) {`
             `p /= 2;`<br>
         `} else {`
             `p = p;`<br>
         `}`<br>
         `PIE->drop_prob_ += p;`

   *  decay the drop probability exponentially:

        ` if (current_qdelay == 0 && PIE->qdelay_old_ == 0) {`<br>
             `PIE->drop_prob_ = PIE->drop_prob_ * 0.98 //1 - 1/64 is sufficient`<br>
         `}`

   *  bound the drop probability:

         `if (PIE->drop_prob_ < 0)`<br>
                  `PIE->drop_prob_ = 0.0`<br>
         `if (PIE->drop_prob_ > 1)`<br>
                  `PIE->drop_prob_ = 1.0`


   *  store the current latency value:

        ` PIE->qdelay_old_ = current_qdelay.`


3. Latency Calculation: The PIE algorithm uses latency to calculate drop probability in one
   of two ways:

   *  It estimates the current queuing latency using Little's law 

       `  current_qdelay = queue_.byte_length()/dequeue_rate;`

   *  It may use other techniques for calculating queuing latency, e.g.,
      time-stamp the packets at enqueue, and use the timestamps to
      calculate latency during dequeue.

4. Burst Tolerance: PIE allows bursts of traffic that create finite-duration
   events in which current queuing latency exceeds QDELAY_REF without
   triggering packet drops.  

   To implement the burst tolerance function, two basic components of
   PIE are involved: "random dropping" and "drop probability
   calculation".  The PIE algorithm does the following:

   *  In the "random dropping" block and upon packet arrival, PIE checks
      the following:

      Upon a packet enqueue,<br>
         `if PIE->burst_allowance_ > 0`<br>
            `enqueue packet;`<br>
         `else`<br>
           ` randomly drop a packet with a probability of PIE->drop_prob_.`<br>

         `if (PIE->drop_prob_ == 0 and current_qdelay < QDELAY_REF/2 and`<br>
             `PIE->qdelay_old_ < QDELAY_REF/2)`<br>
             `PIE->burst_allowance_ = MAX_BURST;`<br>

   *  In the "drop probability calculation" block, PIE additionally
      calculates:

     ` PIE->burst_allowance_ = max(0,PIE->burst_allowance_ - T_UPDATE);`


The burst allowance, noted by PIE->burst_allowance_, is initialized to MAX_BURST.  As long as PIE->burst_allowance_ is above zero, an incoming packet will be enqueued, bypassing the random drop process. During each update instance, the value of PIE->burst_allowance_ is decremented by the update period, T_UPDATE, and is bottomed at 0. When PIE->drop_prob_ equals 0 and both the current and previous samples of estimated latency are less than half of QDELAY_REF, PIE->burst_allowance_ is reset to MAX_BURST.





