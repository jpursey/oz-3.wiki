## Microcode Assembly

Instructions for the OZ-3 CPU are implemented entirely in microcode assembly. Like regular assembly language, microcode assembly consists of very small individual instructions that can be put together to make a larger program, or in this case, a regular assembly instruction. However, microcode instructions are much simpler and more constrained in what they can do. 

### Instruction Definition

All instructions for the OZ-3 are defined by a 16-bit code word, and then zero or more 16-bit values that immediately follow. The instruction definition specifies how the 16-bit code word is parsed. The high order byte is the instruction type or category and corresponds to a name (for instance, `MOV`) and the low order byte contains a bit code that may include up to two embedded argument codes which can be a 16-bit register index, 32-bit register index, or an unsigned integer value.

    0 0 0 0 0 1 1 0|0 1 0|r r r|# #
    \-------------/ \---/ \---/ \-/
         type        sub  arg1  arg1

* **type:** The high order byte is the type, in the example this is 6
* **sub:** Additional bits not allocated to the *type* or arguments define a sub-type, which can define a totally different microcode program.
* **arg1/arg2:** Up to two arguments may be embedded in the low order byte and may be 1 to 8 bits (no more than 8 bits total, of course). Each argument can be one of three types:
  * *16-bit register:* The argument is any of the 8 general purpose 16-bit registers `R0` to `R7` (3 bits). The first argument is given the name `a` in microcode and the second argument is given the name `b` in microcode.
  * *32-bit register:* The argument is any of the 4 general purpose 32-bit registers `D0` to `D3` (2 bits). The first argument is given the names `a0` and `a1` in microcode for the first and second words of the 32-bit register. The second argument is given the names `b0` and `b1` in microcode.
  * *immediate value:* The argument is an unsigned integer (1 to 8 bits). The first argument is loaded into register `C0` and the second argument is loaded into register `C1` before the microcode executes. 

### Instruction Code Format

Each instruction microcode opcode may have an optional label, and zero, one, or two arguments, and a terminating semicolon. For example, here is a pointless instruction that demonstrates 0, 1, and 2 arguments and a label:

    LD(C0);
    UL;
    @label:ADDI(a,1);
    JC(NZ,@label);

Microcode assembly is also written entirely without whitespace. The above is written on separate lines for readability, but when passed to the microcode compiler as part of an instruction definition, all whitespace must be removed. In this case:

    LD(C0);UL;@label:ADDI(a,1);JC(NZ,@label);

### Argument Types

Microcode operations take arguments of specific types:

* **`r`:** Word register. In microcode assembly, this may be any explicitly named word register (e.g. `R0`, `PC`, `ST`, etc.) or a register provided from the instruction code (`a` or `b` for word args; `a0`, `a1`, `b0`, or `b1` for low/high word parts of dword args `A` and `B`). There are some registers that can't be permanently changed via standard microcode (this does mean they can be used as temporary storage within an instruction's microcode, as they will be restored automatically):
  * The `ST` register is set to the internal `MSR` register at the end of the instruction (which starts as equal to `ST`). To change the persistent value of `ST`, use the `MSTC`/`MSTS`/`MSTX`/`MSTM` operations to set `MST` and return with the `MSTR` operation.
  * The `BM` register specifies the memory bank mapping and is reset to the actual memory bank binding at the end of the instruction. To change the persistent value of `BM` (and the associated bank mapping), use the `CBK` microcode.
* **`v`:** Immediate value. This is an 8-bit signed value. In microcode assembly, this is an explicit integer in the range [-128,127].
* **`b`:** Memory bank. In microcode assembly this must be one of `CODE`, `STACK`, `DATA`, or `EXTRA`.
* **`s`:** Status `ZSCOI` flag mask. In microcode assembly, this is any combination of `Z`, `S`, `C`, `O`, `I`, and `_` characters (e.g. `ZC` or `Z_C_` or just `_` to indicate no flags).
* **`c`:** `ZSCO` flag condition. In microcode assembly, this is one of the following: `Z`, `NZ`, `S`, `NS`, `C`, `NC`, `O`, or `NO`.
* **`a`:** Relative microcode address. In microcode assembly, this is an integer value that is added to the microcode program counter (`MPC`) to jump to a new location in the microcode program. It can also be an @ label to jump to the specified instruction with the same label.
* **`p`:** Port mode. In microcode assembly, this is any combination of `T`, `S`, `A`, and `_` characters (e.g. `TA` or `T_A` or just `_` to indicate no mode flags).