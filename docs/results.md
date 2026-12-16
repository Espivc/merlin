# Results (simulation)

All results are simulation, frozen v8b body, unless stated.

- Walk: 0.089 / 0.184 / 0.258 / 0.309 m/s at commands 0.1-0.4 m/s, gate PASS 10/10
- VelStand get-up: rise 100/100/100, lens roll 0.79 degrees
- ObjectPick: 256/256 in gate, median lift 138mm
- GroundPick: 320/320
- Sit-stand: 64/64
- FallSafe: 64/64
- Ball detector: 460/462 = 99.6%, median error 2.9mm, vs YOLOE 85.9%
- Isaac follow-ball: 16/16, 0 falls
- Kick recovery: leftover lean 0.22-0.26 degrees, better than baseline
