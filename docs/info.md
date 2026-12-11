## How it works

Four D flip-flops store a four-bit state. When `LOAD` (`ui[1]`) is high, the next rising clock edge loads all four bits from `ui[4]` through `ui[7]`. Otherwise, `HOLD` (`ui[0]`) selects whether that edge keeps the state or shifts it. An active-low reset clears the state to `0000`.

In shift mode the next state, in `Q0 Q1 Q2 Q3` order, is `(XNOR(Q2, Q3), Q0, Q1, Q2)`. The state is available on `uo[0]` through `uo[3]`. Each of `uo[4]` through `uo[7]` continuously XORs a state bit with its corresponding data input. The all-ones state is a fixed point. Use another seed for a shift demonstration.

## How to test

1. Assert `RST_N` low and verify `uo[0]` through `uo[3]` read `0000`. Release reset. Use the Step button for a manual rising clock edge in Wokwi.
2. Drive `ui[4]` through `ui[7]` to `1010` in ascending pin order. Set `LOAD=1` and `HOLD=1`. Apply one rising clock edge and verify `STATE=1010`. The XOR outputs read `0000` while the data and state match.
3. Set `LOAD=0` and keep `HOLD=1`. Apply another rising edge. The state should stay at `1010`.
4. Set `HOLD=0`. Apply two more rising edges. The state should read `0101`, then `0010`.
5. Assert `RST_N` low while the clock is low. The state should return to `0000`.

## External hardware

The Wokwi test uses the input DIP switches, the manual Step and Reset buttons, and the LED bar. On a Tiny Tapeout demo board, set the digital inputs and read the dedicated outputs.
