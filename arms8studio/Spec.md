# ARMS8

**8Bit cpu, flat memory $0000..$FFFF**

## Registers

| Register | Width | Description |
|---|---|---|
| R0–R4 | [7:0] | General purpose |
| XL–XH | [7:0] | Extended Register |
| X	    | [15:0] | Composite pointer register (XH:XL) |
| SR | [7:0] | Status register (see below) |
| SP | [15:0] | 16-bit stack pointer; points into the region reserved by `.stack` |
| PC | [15:0] | Current instruction |

## SR bit layout

| Bits | Name | Meaning |
|---|---|---|
| [7:4] | n/a | Reserved |
| [3] | V | Signed overflow |
| [2] | C | Carry out, Not Borrow, Last bit shifted out |
| [1] | N | Result [7] == 1 |
| [0] | Z | Result == 0 |

# LOAD / STORE INSTRUCTIONS

## LI — Load Immediate

Load an immediate 8-bit value into a register.

```asm
LI  #$42, R0
; R0 = $42

LI #$12, XH
LI #$FE, XL
; XH = $12, XL = $FE, X=$12FE 
```

Immediate formats:
- `#` Decimal
- `#$` Hexadecimal
- `#%` Binary

## LEA — Load Effective Address

Calculate an effective address and store it in the destination register.

```asm
LEA R0(R1), R2
; R2 = R1 + R0

LI #$12, XH
LI #$FE, XL
LI #5, R0

LEA R0(X), X
; X = $1303

```

- Calculates an address without accessing memory.
- Does not modify SR flags.
- Intended for pointer arithmetic.
- For an 8-bit base register, `LEA Ri(Rb), Rd` calculates `EA = (Rb + Ri) mod 256` and stores the 8-bit result in `Rd`.
- For the 16-bit pointer, `LEA Ri(X), X` calculates `X = (X + zero_extend(Ri)) mod 65536`.

## LD — Load

Read one byte from memory into a register.

```asm
LD  (R1), R0
; R0 = MEM[R1]

LD  R0(R1), R2
; R2 = MEM[R1 + R0]

LD  (X), R0
; R0 = MEM[X]

LD  R0(X), R1
; R1 = MEM[(X + zero_extend(R0)) mod 65536]

LD #-4(X), R0
; R0 = MEM[(X - 4) mod 65536]

LD #-4(SP), R0
; Read from four bytes below SP
```

- Indexed addresses may use a signed 8-bit immediate displacement:
- The displacement is sign-extended before addition.

## ST — Store

Write one byte from a register into memory.

```asm
ST  R0, (R1)
; MEM[R1] = R0

ST  R2, R0(R1)
; MEM[R1 + R0] = R2

ST  R0, (X)
; MEM[X] = R0

ST  R1, R0(X)
; MEM[(X + zero_extend(R0)) mod 65536] = R1

ST R1, #$FC(X)
; MEM[(X - 4) mod 65536] = R1

```
- Indexed addresses may use a signed 8-bit immediate displacement:
- The displacement is sign-extended before addition; `$FC` is the 8-bit encoding of `-4`.

## TR — Transfer Register

Copy the contents of a source register into a destination register.

```asm
TR  R0, R1
; R1 = R0

TR  R0, XL
; XL = R0
```

- Does not modify the source register.
- Does not modify SR flags.

## BF — Bit Field

Set or clear a single bit in a destination register.

The immediate operand encodes both the bit index and the operation:

| Immediate | Operation |
|---|---|
| `$00`–`$07` | Set bit 0–7 |
| `$80`–`$87` | Clear bit 0–7 |

Examples:

```asm
BF  #3, R0
; Set bit 3

BF  #$83, R0
; Clear bit 3
```

Equivalent semantics:

```c
bit = imm & 7;

if (imm & 0x80)
    Rd &= ~(1 << bit);  // Clear bit
else
    Rd |= (1 << bit);   // Set bit
```

- Does not modify other bits.
- Does not modify SR flags.
- No memory access.

# ARITHMETIC INSTRUCTIONS

All arithmetic operations use 8-bit registers. Results are truncated to 8 bits unless otherwise specified.

## ADD — Addition

Add the source register to the destination register.

```asm
ADD Rs, Rd
; Rd = Rd + Rs
```

Single-operand form: increment the destination register.

```asm
ADD Rd
; Rd = Rd + 1
```

Updates SR flags:
- Z: Result is zero.
- N: Result bit 7 is set.
- C: Carry out.
- V: Signed overflow.

## ADC — Add with Carry

Add the source register and carry flag to the destination register.

```asm
ADC Rs, Rd
; Rd = Rd + Rs + C
```

Updates SR flags: Z, N, C, V.

## SUB — Subtraction

Subtract the source register from the destination register.

```asm
SUB Rs, Rd
; Rd = Rd - Rs
```

Single-operand form: decrement the destination register.

```asm
SUB Rd
; Rd = Rd - 1
```

Updates SR flags:
- Z: Result is zero.
- N: Result bit 7 is set.
- C: No borrow.
- V: Signed overflow.

## SBC — Subtract with Carry

Subtract the source register and borrow (inverted carry) from the destination register.

```asm
SBC Rs, Rd
; Rd = Rd - Rs - (1 - C)
```

Updates SR flags: Z, N, C, V.

C represents NOT Borrow.

## MUL — Signed Multiplication

Multiply the signed source register by the signed destination register.

```asm
MUL Rs, Rd
; Rd = (int8_t)Rd * (int8_t)Rs
```

The result is truncated to 8 bits.

V is set if the signed mathematical product is outside the range -128..127.

Updates SR flags:
- Z: Result is zero.
- N: Result bit 7 is set.
- C: Carry out of bit 7 of the unsigned multiplication.
- V: Signed overflow.

## DIV — Signed Division

Divide the signed destination register by the signed source register.

```asm
DIV Rs, Rd
; Rd = (int8_t)Rd / (int8_t)Rs
```

- Integer division, rounded toward zero; the result is truncated to 8 bits.
- Division by zero: no trap; Rd = $FF, C = 0, V = 1.
- Signed overflow (-128 / -1): result = $80, C = 0, V = 1.
- Otherwise, C = 0 and V = 0.
- Z and N reflect the result.

Updates SR flags: Z, N, C, V.

## REM — Signed Remainder

Calculate the signed remainder of the destination register divided by the source register.

```asm
REM Rs, Rd
; Rd = (int8_t)Rd % (int8_t)Rs
```

- The remainder follows the sign of the dividend.
- Division by zero: no trap; Rd (the dividend) is unchanged, C = 0, V = 1.
- Signed overflow (-128 % -1): result = $00, C = 0, V = 0.
- Otherwise, C = 0 and V = 0.
- Z and N reflect the result.

Updates SR flags: Z, N, C, V.

## CMP — Compare

Compare two registers without modifying either register.

```asm
CMP Rs, Rd
; Calculate Rd - Rs
; Update SR flags
; Rd and Rs remain unchanged
```

Updates SR flags: Z, N, C, V.

# LOGICAL INSTRUCTIONS

All logical operations use 8-bit registers and support both register and immediate operands.

Immediate formats:
- `#` Decimal
- `#$` Hexadecimal
- `#%` Binary

## AND — Bitwise AND

```asm
AND Rs, Rd
; Rd = Rd & Rs

AND #$0F, Rd
; Rd = Rd & $0F
```

## OR — Bitwise OR

```asm
OR Rs, Rd
; Rd = Rd | Rs

OR #$80, Rd
; Rd = Rd | $80
```

## XOR — Bitwise Exclusive OR

```asm
XOR Rs, Rd
; Rd = Rd ^ Rs

XOR #$FF, Rd
; Rd = Rd ^ $FF
```

## NOT — Bitwise Complement

```asm
NOT Rd
; Rd = ~Rd
```

Updates SR flags for all logical instructions:
- Z: Result is zero.
- N: Result bit 7 is set.
- C: Cleared (0).
- V: Cleared (0).

# ROTATION AND SHIFT INSTRUCTIONS

All shift and rotation operations work on 8-bit registers.

## LSL — Logical Shift Left

Shift all bits one position to the left. Insert zero into bit 0.

```asm
LSL Rd
; C = Rd[7]
; Rd = Rd << 1
```

Updates SR flags: Z, N, C, V=0.

## LSR — Logical Shift Right

Shift all bits one position to the right. Insert zero into bit 7.

```asm
LSR Rd
; C = Rd[0]
; Rd = Rd >> 1
```

Updates SR flags: Z, N, C, V=0.

## ASR — Arithmetic Shift Right

Shift all bits one position to the right, preserving the sign bit.

```asm
ASR Rd
; C = Rd[0]
; Rd = signed(Rd) >> 1
```

Updates SR flags: Z, N, C, V=0.

## ROR — Rotate Right

Rotate all bits one position to the right. Bit 0 wraps around into bit 7.

```asm
ROR Rd
; C = Rd[0]
; Rd = (Rd >> 1) | (Rd << 7)
```

Updates SR flags: Z, N, C, V=0.

## ROL — Rotate Left

Rotate all bits one position to the left. Bit 7 wraps around into bit 0.

```asm
ROL Rd
; C = Rd[7]
; Rd = (Rd << 1) | (Rd >> 7)
```

Updates SR flags: Z, N, C, V=0.

## RCL — Rotate through Carry Left

Rotate all bits one position to the left through the carry flag.

```asm
RCL Rd
; New C = Rd[7]
; Rd = (Rd << 1) | Old C
```

Updates SR flags: Z, N, C, V=0.

## RCR — Rotate through Carry Right

Rotate all bits one position to the right through the carry flag.

```asm
RCR Rd
; New C = Rd[0]
; Rd = (Rd >> 1) | (Old C << 7)
```

Updates SR flags: Z, N, C, V=0.

# BRANCH AND CONTROL-FLOW INSTRUCTIONS

All conditional branches use PC-relative addressing.

Branch conditions are evaluated using SR flags:
- N: Negative
- Z: Zero
- C: Carry (Not Borrow)
- V: Signed overflow

## Conditional Branches

| Instruction | Condition | Description |
|---|---|---|
| EQ | Z = 1 | Equal |
| NE | Z = 0 | Not equal |
| HS | C = 1 | Higher or same (unsigned) |
| LO | C = 0 | Lower (unsigned) |
| MI | N = 1 | Minus / negative |
| PL | N = 0 | Plus / non-negative |
| VS | V = 1 | Overflow set |
| VC | V = 0 | Overflow clear |
| HI | C = 1 and Z = 0 | Higher (unsigned) |
| LS | C = 0 or Z = 1 | Lower or same (unsigned) |
| GE | N = V | Greater or equal (signed) |
| LT | N != V | Less than (signed) |
| GT | Z = 0 and N = V | Greater than (signed) |
| LE | Z = 1 or N != V | Less or equal (signed) |

Example:

```asm
CMP R1, R0
EQ  .equal
NE  .not_equal
```

## A — Always Branch

Unconditional branch to the specified target.

```asm
A .target
; PC = target
```

## R — Return from Subroutine

Return to the address saved on the stack.

```asm
R
; PC = POP()
```

Equivalent to:

```asm
POP PC
```

## L — Link and Branch

Call a subroutine by saving the return address on the stack and branching to the target.

```asm
L .subroutine
; PUSH PC
; PC = target
```

Equivalent conceptually to:

```asm
PUSH PC
A .subroutine
```

## Branch Addressing

Conditional branches and A use PC-relative addressing.

The target is calculated using a signed 8-bit displacement, modulo the 64 KB address space:

```c
PC_target = (PC + (int8_t)offset) & 0xFFFF;
```

R does not take a branch displacement. It restores PC from the stack.

L saves the return address and transfers control to its target.

# Assembler Syntax Note

Labels are declared with a trailing colon and referenced without it (for example, `.done:` and `EQ .done`). Separate operands with commas; semicolon (`;`) begins a comment. Immediate values use `#` for decimal, `#$` for hexadecimal, and `#%` for binary.

Assembler directives start with a dot and are written at the beginning of a line: `.org address` sets the assembly origin; `.stack size` reserves a stack region at the current assembly address and defines `.stack` as its top address; `SP` is initialized to that address; `.data [address]` or `.data:` begins a data section, closed by `.end` or by a following `.stack` directive; `.expected: checks` asserts register/flag values at that point and halts execution if a check fails. Data sections accept quoted strings and numeric byte values. A stack is required when the program uses `L`, `R`, or `SP`; otherwise it may be omitted. The stack grows downward: `.stack` is the highest address, and SP starts there. `L` pushes a 16-bit return address and decrements SP by two; `R` pops it and increments SP by two. The stack must be at least two bytes. `ADD #imm, SP` and `SUB #imm, SP` adjust the 16-bit SP without changing SR flags.

```asm
.org $40
    LI #10, R0
    LEA .data, R1
.expected: R0=$0A, C=0 
    HLT
.data
    "Hi", 0x00
.stack 256
.end
```
