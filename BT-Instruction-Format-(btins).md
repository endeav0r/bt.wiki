# Instructions and Operands

Instructions are called, "btins," and operands, "boper."

There are two types of boper, variables and constants. Both have bit-widths, where variables have a string identifier, and constants have a value.

Unless specified, instructions operate over operands of the same bit-width only.

All stores and loads are 8-bits.

# Instruction Set

## Arithmetic
Instructions: add, sub, umul, udiv, umod, and, or, xor, shl shr

All operands for arithmetic instructions must be of the same width. There are no exceptions.

    OP BOPER_VARIABLE, BOPER, BOPER
    
    add tmp:32, eax:32, 0x8:32

## Comparison
Instructions: cmpeq, cmpltu, cmplts, cmpleu, cmples

Takes one flag variable of bit-width 1, and two operands of equal bit widths. Performs the necessary comparison on the two passed operands and sets the result to 1 if the condition evaluated true, and 0 if the condition evaluated false.

    OP BOPER_VARIABLE:1, BOPER, BOPER

    cmpeq zf:1, eax:32, 0x0:32

**Operand Manipulation**: sext, zext, trun

Takes two operands of differing bit-width and sign-extends (sext), zero-extends (zext), or truncates the second operand, placing the result in the first operand.

    OP BOPER_VARIABLE, BOPER

    sext eax:32, al:8
    zext eax:32, al:8
    trun al:8, eax:32

**Memory**: load, store

Takes an operand for address and an 8-bit operand for value, and performs loads/stores

    OP BOPER, BOPER

    load value:8, address:32
    store address:32, value:8

**Miscellaneous**: hlt

Takes no operands. Will stop execution of the machine.