**GUIDE IN PROGRESS**

Function decompilation is one of the core areas of a decomp. In the ROM, functions are encoded as ARM (or THUMB) assembly code, and the goal is to transform this assembly into C code that produces the exact same lines of assembly when compiled. C code is easier to read and modify than assembly, making a decompiled C function easier to hack or research with.

To decompile a function, you need to know both ARM assembly and C. It is also helpful (but not required) to use a reverse engineering tool like [Ghidra](https://ghidra-sre.org/) or [IDA](https://hex-rays.com/ida-pro/). This tutorial will use Ghidra, as it is free.

If you are not familiar with ARM assembly or Ghidra, you can check out [Reverse Engineering a DS Game](https://www.starcubelabs.com/reverse-engineering-ds/) for a primer on reverse engineering, including steps to set up Ghidra with EoS symbols and an introduction to reading ARM assembly. You can also look at [Whirlwind Tour of ARM Assembly](https://www.coranac.com/tonc/text/asm.htm#sec-arm) for a more thorough ARM assembly reference.

## Setting up a function for decomp
The first order of business is to pick a function to decompile. The functions are located in `.s` files within the `asm` directory, surrounded by an `arm_func_start` and `arm_func_end` (or their THUMB equivalents). As for which function to pick, this is up to you: perhaps you are new to function decomp and want a small function to ease into the process, or you are a hacker who wants to decomp a specific function to edit that function as C code instead of assembly, or you don't mind either way and just pick the first function in a file.

Once you have your function, you'll need a workflow where you can write some C code, compile it to assembly, and compare the compiled assembly code vs. the original assembly code. A common website for this is [decomp.me](https://decomp.me/).

