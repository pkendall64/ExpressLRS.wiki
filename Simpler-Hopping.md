We hop frequencies every 4 packet intervals.

Idea.

<pre>
When we connect, set the time for next hop to now + 4 intervals
As we receive packets, calculate the nonce from the CRC
if nonce==0 set next hop-time to now + 3.25 internals
if nonce==1 set next hop-time to now + 2.25 internals
if nonce==2 set next hop-time to now + 1.25 internals
If nonce==3 or Hop timeout, hop to next Freq, set time out to now + 4 intervals.
</pre>