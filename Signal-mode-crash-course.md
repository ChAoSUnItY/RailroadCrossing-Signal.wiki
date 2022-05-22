> If you're already famaliar with Railcraft's signal aspect, there's no differences.

## Overview

Signal lights take the major part of Railroad Crossing: Signal, once you get through this crashcourse, you'll almost
learn about most things in this mod.

## Paired block signals

Assuming we have a working signal block (interval) looks like below:

![2022-05-23_04 16 49](https://user-images.githubusercontent.com/43753315/169714403-216e06c6-a1d6-4c8e-890e-d55164d33525.png)

The left-near and right-near signal is single head block signal, which are the blocks you should focus on.

## Signal modes

There are 3 signal modes: red, yellow and green. Each colors represents different meanings. For red, it represents
there are at least 1 minecarts in the signal block (interval), and one of them is either approaching to the signal
that lighting in this signal mode or stopping in the signal block (interval). for yellow, it represents there are 
at least 1 minecarts in the signal block (interval), and none of them is either approaching to the signal
that lighting in this signal mode or stopping in the signal block (interval); for green, it represents there's no
minecarts in the signal block (interval).

## Example
![2022-05-23_04 17 37](https://user-images.githubusercontent.com/43753315/169714640-94be126b-04fc-4e93-a21e-19ed8d6e74a1.png)

We can see that there's a minecart at the right side of signal block (interval), and it's already in the block (interval)
(lights are not green), and signal at right side is emitting yellow light, which indicates that the cart is moving left;
and signal at left side is emitting red light, which indicates that the cart is approaching to the signal on the left.

## Other signal lights

Except red, yellow and green, there are blink red and blink yellow, which aren't really considered to be a signal light in
a working singal block (interval). Blink red indicates no signal is paired with, and blink yellow indicates the signal is 
in either tuning or surveying session.

## Note

In 0.1.0, the algorithm used to indicates which signal the cart is approaching is quite broken: when the cart passes the 
signal it's appoaching, it will cause the signal emits wrong signal light, there's no workaround for this at this moment.