AVX (Advanced Vector Extensions) is an extension for the set of instructions on an x86 processor. They were added to expand the capabilities of single and double precision operations from 128 bits to 256 bits. 

In 2013, Intel launched new processors that included AVX2. This new update to the AVX instructions expands the packed integer capabilities of AVX from 128 bits to 256 bits.

## SIMD

A SIMD computing element executes the same operation on multiple data items simultaneously. Such operations can be addition, subtraction, multiplication,, division, among others. Due to this, faster algorithmic processing can take place, since the CPU can carry out multiple operations in parallel.

## Registers in AVX

x86-64 processors that incorporated AVX use 16 256-wide registers named YMM0 - YMM15, the low order 128 bits correspond to a XMM register. This can be seen more clearly on image 1.

<img width="382" alt="Registros XMM" src="https://user-images.githubusercontent.com/104535194/177020850-695f1c36-67d8-4794-8dd8-b3ec6a328974.png">

Image 1: YMM and XMM registers

## Instruction Syntax

Most AVX instructions use a three-operand format that consists of two source operands and one destination operand. The general syntax that's employed for AVX instructions is InstrMnemonic DesOP,SrcOp1,SrcOp2.

## References
[Modern X86 Assembly Language Programming](https://github.com/ECCIUCRLQ/proyecto-chikistrikis/blob/main/documents/Modern_X86_Assembly_Language_Programming_Covers_X86_64_Bit%2C_Avx.pdf)


--------------------------------------------------------------------------------------------

[Return to Home](https://github.com/ECCIUCRLQ/proyecto-chikistrikis/wiki)