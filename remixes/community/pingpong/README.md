# `pingpong`

**pingpong** is [`octabam`](../../octabam/README.md) with [DELAY PINGPONG](../../../modules/delay-pingpong/README.md)
in place of the stock DELAY. Every other module, setting and window pin is `octabam`'s.

DELAY PINGPONG keeps stock DELAY's id, knobs and DSP code. X on page 2 becomes a signed knob:
0 and 1 are stock OFF and ON, 2..63 slide the input right so a mono source ping-pongs, and
-1..-64 blend each side's repeats into the other (-32 is mono).

```bash
make image REMIX=pingpong BUILD=<n>     # card image, .syx, and "PINGPONG <n>.RMX" for REMIX SWITCH
```
