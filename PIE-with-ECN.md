## PIE with ECN

Like any other AQM, PIE can also be implemented with ECN.

PIE supports ECN by marking (rather than dropping) ECN-capable packets [ECN]. An additional threshold called **"mark_ecnth"**, which acts as a safeguard: if the calculated drop probability exceeds mark_ecnth, PIE reverts to packet-dropping for ECN-capable packets.  The variable mark_ecnth SHOULD be set to 0.1 (10%).

   *  To support ECN, following changes are made to the "random drop with a probability of
      PIE->drop_prob_" function in the "random dropping" block:

      Upon a packet enqueue,<br>

        ` if rand() < PIE->drop_prob_:`<br>
          `if PIE->drop_prob_ < mark_ecnth && ecn_capable_packet == TRUE:`<br>
             `mark packet;`<br>
          `else`<br>
             `drop packet;`<br>