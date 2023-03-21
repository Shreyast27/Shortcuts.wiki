### Set up and Hold Time


Considering D-type edge-triggered, Flip Flops (FF’s) 
Just before and just after the clock edge, there is a critical time region where the D input must not change.

![set](https://cdn.sparkfun.com/assets/7/c/8/9/f/51e5c089ce395f8a16000000.png)

The region just before the clock edge is called setup time (tsu)
I The region just after the clock edge is called hold time (th)

I If the D input changes within the ts u and th window, Q may:
I Follow D correctly
I Follow D incorrectly
I Assume a metastable state for an indeterminate time followed by a
transition to logic 1 or logic 0.