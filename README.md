# GateCalc-4: Gate-Level 4-Bit Calculator in Simulink

A 4-bit calculator that performs **addition, subtraction, multiplication and division** and is built **only from logic gates** (AND, OR, XOR, NOT) in MATLAB Simulink. There are no Add, Product or Divide blocks anywhere in the design.

- **Tool:** MATLAB / Simulink R2026b
- **Model:** `calculator.slx`

## How it works

```
 9 keys (A) --> [BCD encoder] --4 bits--> [1:4 demux] --\
                                                         >-- [Adder | Subtractor | Multiplier | Divider] --> displays
 9 keys (B) --> [BCD encoder] --4 bits--> [1:4 demux] --/
                                           ^ 2-bit operation select
```

1. **Keypad to BCD.** Two encoders (one per operand) turn keys 1-9 into a 4-bit value using OR gates. No key pressed means 0.
2. **Operand routing.** Eight small decoders (4 AND + 4 NOT each, one per operand bit) use the 2-bit operation select to send each operand bit only to the chosen unit.
3. **Arithmetic units**, all gate-level:

| Unit | Output | Notes |
|---|---|---|
| Adder | 5-bit sum (`A0`-`A4`) | Half adder followed by three full adders (ripple carry) |
| Subtractor | 5-bit result (`S0`-`S4`) | Two's complement, so `S4 = 1` means A < B |
| Multiplier | 8-bit product (`M0`-`M7`) | AND-gate partial products, adder array (see known issues) |
| Divider | 4-bit quotient `Q0`-`Q3`, 4-bit remainder `R0`-`R3` | Gate-level array divider |

**Operation select** (`Constant9` = MSB, `Constant10` = LSB): `00` add, `01` subtract, `10` multiply, `11` divide.

**Keypad:** operand A uses `Constant` ... `Constant8` for keys 1-9. Operand B uses `Constant27` ... `Constant35`. Set exactly one key to 1 (or none for 0).

### Size

| Block | Gates |
|---|---|
| BCD encoders (2) | 8 |
| Demux/routing (8) | 64 |
| Adder | 17 |
| Subtractor | 24 |
| Multiplier | 60 |
| Divider | 208 |
| **Total** | **381** |

## How to run

1. Open `calculator.slx` in MATLAB R2026b or later.
2. Set the operation select and one key per operand (Constant blocks on the left).
3. Press **Run** and read the Display blocks.

Example: A = 7, B = 2, select `11` gives `Q = 3` (`Q3Q2Q1Q0 = 0011`) and `R = 1` (`R3R2R1R0 = 0001`).


| Operation | Passed | Notes |
|---|---|---|
| Addition | 100 / 100 | |
| Subtraction | 100 / 100 | Negative results are 5-bit two's complement |
| Multiplication | **100 / 100** | |
| Division | 90 / 90 | `B = 0` excluded (undefined) |

These results come from evaluating the gate netlist stored in `calculator.slx`. Re-run `verify_calculator` in Simulink to confirm them on your machine.

## Known issues

- **Divide by zero** is not trapped. With `B = 0` the divider outputs `Q = 15` and `R = A`.
- **Divider output when idle.** When another operation is selected, `Q` reads 15 because the idle divider sees `B = 0`. The other three units correctly read 0 when idle.
- Only one key per operand may be active. The OR-based encoder does not handle simultaneous keys.
- Inputs are Constant blocks rather than switches, and outputs are raw binary.

## Circuit diagrams

### Top level
<p align="center">
  <img src="Screenshot 2026-12-17 090859.png" alt="Top-level Simulink model" width="500">
</p>

### Keypad to BCD encoder
<p align="center">
  <img src="Screenshot 2026-12-17 090116.png" alt="BCD encoder built from OR gates" width="600">
</p>

### Operand routing (demux)
<p align="center">
  <img src="Screenshot 2026-12-17 090206.png" alt="1-to-4 demux built from AND and NOT gates" width="400">
</p>

### Adder
<p align="center">
  <img src="Screenshot 2026-12-17 090320.png" alt="4-bit ripple-carry adder" width="900">
</p>

### Subtractor
<p align="center">
  <img src="Screenshot 2026-12-17 090606.png" alt="4-bit subtractor" width="900">
</p>

### Multiplier
<p align="center">
  <img src="Screenshot 2026-12-17 090724.png" alt="4x4 multiplier" width="900">
</p>

### Divider
<p align="center">
  <img src="Screenshot 2026-12-17 090830.png" alt="4-bit array divider" width="900">
</p>
