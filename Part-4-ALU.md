## 1. 2's complement

**Idea:** subtraction becomes addition: `A − B = A + (−B)`, so one adder does both.

### Negating a number (2 steps)

1. Flip all bits.
2. Add 1.

**Example, −5 in 8 bits:**

```text
 5    = 00000101
flip  = 11111010
+1    = 11111011   (−5)
```

**Example: 9 − 5**

```text
 9  = 00001001
−5  = 11111011
sum = 1 00000100  → drop the carry → 00000100 = 4 ✔
```
**Example: 5 − 9 (negative result)**

```text
 5  = 00000101
−9  = 11110111
sum = 11111100  → leading 1 = negative
```
Negate to read it: flip → `00000011`, +1 → `00000100` = 4, so the result is **−4** ✔

### Key facts

- Leftmost bit is the sign (0 = positive, 1 = negative).
- 8-bit range: −128 to +127.
- Only one zero.
- Overflow: two positives giving a negative (or vice versa) means the result didn't fit.

### In hardware

XOR each bit of B with a "subtract" signal (flips the bits) and wire that same signal to the adder's carry-in (adds 1).

## 2. ALU Design
Here is an 8-bit adder/subtractor circuit I built using the adder and D flipflop in `Digital`. If you pay attention to the screenshot, input from A (11) and B(10) result in the output (101). 

![8-bit-adder](Image-assets/Part-4-ALU/8-bit-adder.png)

## 3. Building the ALU

Below is the euivalent circuit using the 74LSXX family of chips. Register A is loading 8 (1000) to ALU and Register B is loading 10(1010) to ALU. The output 18 (10010) is laoded in bus.

![8-bit-ALU](Image-assets/Part-4-ALU/8-bit-ALU.gif)

And just to zoom into the ALU part of the circuit, here is how it looks

![ALU Part](Image-assets/Part-4-ALU/ALU-Part-Only.png)


