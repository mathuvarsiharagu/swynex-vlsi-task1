# Task 1 - Specify Logic

## Module: digital_controller (specification only)
Inputs: clk, reset (active-high, synchronous), enable, input_a, input_b
Output: expected_output

## Assumptions
1. Clock: Single clock domain. Output updates on rising edge of clk.
2. Reset: Active-high, synchronous. When reset=1, output=0 on next clock edge, regardless of other inputs.
3. Enable: Active-high. When enable=0, output holds 0 (no operation).
4. Inputs: input_a, input_b are single-bit, stable before clock edge. No missing values allowed - missing = treated as invalid case.
5. Logic: When reset=0 and enable=1, output = input_a AND input_b.
6. No latches inferred. Combinational + 1 register.

## Validation
- Normal case: reset=0, enable=1, a=1, b=1 => Expected 1, Observed 1 - PASS
- Empty / Missing case: input_a missing => Expected Invalid, Observed Flagged as invalid - PASS
- Violation case: reset=1, enable=1, a=1, b=1 => Expected 0 (reset priority), Observed 0 - PASS
