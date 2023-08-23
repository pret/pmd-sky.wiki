**GUIDE IN PROGRESS**

Function decompilation is one of the core areas of a decomp project. In the ROM, functions are encoded as ARM (or THUMB) assembly code, and the goal is to transform this assembly into C code that produces the exact same lines of assembly when compiled. C code is easier to read and modify than assembly, making a decompiled C function easier to hack or research with.

To decompile a function, you need to know both ARM assembly and C. It is also helpful (but not required) to use a reverse engineering tool like [Ghidra](https://ghidra-sre.org/) or [IDA](https://hex-rays.com/ida-pro/). This tutorial will use Ghidra, as it is free.

If you are not familiar with ARM assembly or Ghidra, you can check out [Reverse Engineering a DS Game](https://www.starcubelabs.com/reverse-engineering-ds/) for a primer on reverse engineering, including steps to set up Ghidra with EoS symbols and an introduction to reading ARM assembly. You can also look at [Whirlwind Tour of ARM Assembly](https://www.coranac.com/tonc/text/asm.htm#sec-arm) for a more thorough ARM assembly reference.

## Setting up a function for decomp
The first order of business is to pick a function to decompile. The functions are located in `.s` files within the `asm` directory, surrounded by an `arm_func_start` and `arm_func_end` (or their THUMB equivalents). As for which function to pick, this is up to you: perhaps you are new to function decomp and want a small function to ease into the process, or you are a hacker who wants to decomp a specific function to edit that function as C code instead of assembly, or you don't mind either way and just pick the first function in a file.

Once you pick a function, you'll need a workflow where you can write some C code, compile it to assembly, and compare the compiled assembly code with the original assembly code to see if they match. A common website for this is [decomp.me](https://decomp.me/).

![Screenshot 2023-08-22 at 10 41 38 PM](https://github.com/pret/pmd-sky/assets/6516839/105ff106-a1f8-4d3d-bff3-9f0e7da63bdc)

Click "Start decomping" to begin setting up a function decomp environment ("scratch"). You can optionally sign into your GitHub account in decomp.me to keep track of all scratches you've created.

You'll be prompted to create a new scratch by filling in a couple of fields.
* Choose the DS (ARMv5TE) platform and the _Pokémon HeartGold/SoulSilver_ preset (which EoS also uses currently). This will set up the compiler and flags to match the compiler used by the EoS decomp.
* In "Diff label", enter the name of the function you plan to decomp.
* In "Target assembly", place the entire function from the `.s` file, including the `arm_func_start` and `arm_func_end`.
* "Context" can contain definitions such as typedefs, structs, enums, and `extern` functions. It is technically not required, but using it will keep function source code clean when working on the scratch. You can use [m2ctx](https://github.com/pret/pmd-sky/tree/main/tools/m2ctx) to generate a default context with typedefs used by the project, or manually grab the typedefs from [nitro/types.h](https://github.com/pret/pmd-sky/blob/main/lib/include/nitro/types.h).

![Screenshot 2023-08-22 at 10 51 58 PM](https://github.com/pret/pmd-sky/assets/6516839/15d1ddc3-c757-4efd-abce-7917b05f9a95)

If you filled in all fields correctly, "Create scratch" will create the scratch. The creation may fail if there are errors parsing the target assembly code, in which case you should review the parsing errors and the above instructions to see what went wrong. When the scratch is created, you'll be taken to the screen below.

![Screenshot 2023-08-22 at 11 06 52 PM](https://github.com/pret/pmd-sky/assets/6516839/75c0e90b-f32d-418f-92e0-2f75db9e3637)

