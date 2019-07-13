# DLC-1

The first computer is a Turing-complete 4-bit computer. The reasoning behind choosing 4-bit, is so that the size and hardware required is kept down. This is the perfect proof-of-concept to show how computers work. Perfect for getting started with building your own computers from the ground up.

[TOC]



## Instruction set

### Basic instructions

#### NOP

No operations (basically a wait instruction)

#### INC

Increment a variable, is equal to 

> ADD 1

#### LDA

Load information into the A register

#### LDB

Load information into the B register

#### SWP

Swap the contents of the A and B registers

#### JMP

Jump to different address locations, based on the result from conditional tests.

### Arithmetic

#### LOGIC

Basic logic operations

#### ADD

Arithmetic addition,

Operates on register A

#### SUB

Arithmetic subtraction

Operates on register A

#### EQ

when A is equal to B the EQ flag will be set (for JMP instructions).

#### LT

When A is less than B the LT flag will be set (for JMP instructions).

#### GT

When A is greater than B the GT flag will be set (for JMP instructions).

### Extra

#### LSL

logical shift left without wrap-around.

#### LSR

logical shift right without wrap-around.

#### MOV (I/O)

This instruction can move information around, to and from:

- RAM
- Registers
- I/O registers

