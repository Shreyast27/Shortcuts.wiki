### Set up and Hold Time


Considering D-type edge-triggered, Flip Flops (FF’s) 
Just before and just after the clock edge, there is a critical time region where the D input must not change.

![set](https://cdn.sparkfun.com/assets/7/c/8/9/f/51e5c089ce395f8a16000000.png)

* The region just before the clock edge is called setup time (tsu)
* The region just after the clock edge is called hold time (th)

If the D input changes within the tsu and th window, Q may:
Follow D correctly
Follow D incorrectly
Assume a metastable state for an indeterminate time followed by a transition to logic 1 or logic 0.