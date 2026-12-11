# 4-bit LFSR with Parallel Seed Load

A gate-level Tiny Tapeout design built in Wokwi. Four D flip-flops store the state of an XNOR-feedback shift register. Four load multiplexers allow an external seed to be loaded on one rising clock edge. The same four data pins feed a combinational XOR output during normal operation.

[Run in Wokwi](https://wokwi.com/projects/483125072319425537) · [Open the 3D layout](https://gds-viewer.tinytapeout.com/?model=https://asdshf.github.io/tt-lfsr-parallel-seed/tinytapeout.oas&pdk=ihp-sg13cmos5l) · [IHP 27a submission](https://github.com/TinyTapeout/tinytapeout-ihp-27a/pull/61)

## Interface

| Pins | Function |
| --- | --- |
| CLK | Rising-edge clock |
| RST_N | Asynchronous active-low reset to 0000 |
| IN0 | HOLD. High keeps the current state when LOAD is low |
| IN1 | LOAD. High copies all four data inputs into the register on the next rising edge |
| IN2, IN3 | Unused |
| IN4–IN7 | DATA0–DATA3, used for both seed and XOR data |
| OUT0–OUT3 | STATE0–STATE3 in Q0, Q1, Q2, Q3 order |
| OUT4–OUT7 | DATA0–DATA3 XORed with the corresponding state bits |

With reset released, the next rising edge applies load, hold or shift in that priority order. In shift mode, the next state is (XNOR(Q2, Q3), Q0, Q1, Q2). The state 1111 is a fixed point. The other 15 states form a cycle.

## Verification

The Wokwi logic-analyzer capture confirmed the following sequence. State words are written in Q0-through-Q3 order.

| Test input | Observed state |
| --- | --- |
| Assert reset | 0000 |
| Set LOAD and HOLD high, present seed 1010, then step | 1010 |
| Clear LOAD, keep HOLD high, then step | 1010 |
| Clear HOLD and step twice | 0101, then 0010 |
| Assert reset while the clock is low | 0000 |

See [the datasheet source](docs/info.md) for the complete test procedure. The 15-state cycle was also checked with a functional model of the saved gate-level connections.

## Physical layout

The [IHP GDS build](https://github.com/asdshf/tt-lfsr-parallel-seed/actions/runs/48827245901) reported 49 cells excluding fill and tap cells, 11.488% utilisation, and 981 µm of routed wire. The design was submitted as a micro tile for Tiny Tapeout IHP 27a.

![Routed layout of the LFSR micro tile](https://asdshf.github.io/tt-lfsr-parallel-seed/gds_render.png)

[Apache License 2.0](LICENSE)
