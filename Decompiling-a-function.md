**GUIDE IN PROGRESS**

Function decompilation (decomp) is one of the core areas of a decomp project. In the ROM, functions are encoded as ARM (or THUMB) assembly code, and the goal is to transform this assembly into C code that produces the exact same lines of assembly when compiled. C code is easier to read and modify than assembly, making a decompiled C function easier to hack or research with.

To decompile a function, you need to know both ARM assembly and C. It is also helpful (but not required) to use a reverse engineering tool like [Ghidra](https://ghidra-sre.org/) or [IDA](https://hex-rays.com/ida-pro/).

If you are not familiar with ARM assembly or Ghidra, you can check out [Reverse Engineering a DS Game](https://www.starcubelabs.com/reverse-engineering-ds/) for a primer on reverse engineering, including steps to set up Ghidra with EoS symbols and an introduction to reading ARM assembly. You can also look at [Whirlwind Tour of ARM Assembly](https://www.coranac.com/tonc/text/asm.htm#sec-arm) for a more thorough ARM assembly reference.

## Setting up a function for decomp
The first order of business is to pick a function to decompile. The functions are located in `.s` files within the `asm` directory, surrounded by an `arm_func_start` and `arm_func_end` (or their THUMB equivalents). As for which function to pick, this is up to you: perhaps you are new to function decomp and want a small function to ease into the process, or you are a hacker who wants to decomp a specific function to edit that function as C code instead of assembly, or you don't mind either way and just pick the first function in a file.

Once you pick a function, you'll need a workflow where you can write some C code, compile it to assembly, and compare the compiled assembly code with the original assembly code to see if they match. A common website for this is [decomp.me](https://decomp.me/).

![Screenshot 2023-08-22 at 10 41 38 PM](https://github.com/pret/pmd-sky/assets/6516839/105ff106-a1f8-4d3d-bff3-9f0e7da63bdc)

Click "Start decomping" to begin setting up a function decomp environment ("scratch"). You can optionally sign into your GitHub account in decomp.me to keep track of all scratches you've created.

You'll be prompted to create a new scratch by filling in a couple of fields.
* Choose the DS (ARMv5TE) platform and the _Pokémon HeartGold/SoulSilver_ preset (which EoS also uses currently). This will set up the compiler and flags to match the compiler used by the EoS decomp.
* In "Diff label", enter the name of the function you plan to decompile.
* In "Target assembly", place the entire function from the `.s` file, including the `arm_func_start` and `arm_func_end`.
* "Context" can contain definitions such as typedefs, structs, enums, and `extern` functions. It is technically not required, but using it will keep function source code clean when working on the scratch. You can grab a default context from [nitro/types.h](https://github.com/pret/pmd-sky/blob/main/lib/include/nitro/types.h); exclude all the `#ifdef`s and take the typedefs along with these three `#define`s:
```
#define TRUE 1
#define FALSE 0
#define NULL ((void *)0)
```

![Screenshot 2023-08-23 at 10 35 06 PM](https://github.com/pret/pmd-sky/assets/6516839/c3cee573-0e94-4103-815f-559a37e14d66)

If you filled in all fields correctly, "Create scratch" will create the scratch. The creation may fail if there are errors parsing the target assembly code, in which case you should review the parsing errors and the above instructions to see what went wrong. When the scratch is created, you'll be taken to the screen below.

![Screenshot 2023-08-23 at 10 36 05 PM](https://github.com/pret/pmd-sky/assets/6516839/4e2092c9-10ac-40d0-a241-1eecedcb3e34)

You'll see an empty C function on the left and the assembly comparison on the right, including the target assembly you inputted during setup. With an empty C function, the compiled (current) assembly is only a `bx lr` to return from the function.

## Decompiling the function
At this point, you can begin decompiling the function. A common approach is to start with the output from an automated decompiler, like the ones in Ghidra or IDA, and clean up the code from there. Alternatively, you can write C code from scratch by looking at the target assembly. If you haven't decompiled before, I recommend starting from scratch to learn the function decompiling process. You can then try using an automated decompiler on later functions to see if you prefer this approach.

If you want to follow along with the function used in this guide, here is the target assembly:
```
	arm_func_start ov29_022E0354
ov29_022E0354: ; 0x022E0354
	cmp r0, #0
	moveq r0, #0
	bxeq lr
	ldr r0, [r0]
	cmp r0, #0
	movne r0, #1
	moveq r0, #0
	and r0, r0, #0xff
	bx lr
	arm_func_end ov29_022E0354
```

Alternatively, if you are having trouble with the setup process, you can use [this scratch](https://decomp.me/scratch/madZ5) to see how a  scratch looks like when set up, including the target assembly, context, and compiler options.

### Decompiling a function from scratch
When decompiling from scratch, you'll be reading through the target assembly and translating this to C code. This section will step through that process.

Let's start with the first three lines of assembly.
```
cmp r0, #0
moveq r0, #0
bxeq lr
```
`r0` is immediately used without being assigned to, so it is a parameter to the function. You can arbitrarily pick a type (say, `s32`) to start with. Note that you should use the typedefs in the context instead of primitive types like `int` and `long`.
```
void ov29_022E0354(s32 param_0)
```
The parameter is compared to 0. If it is 0, then return 0 from the function.
```
if (param_0 == 0)
{
    return 0;
}
```
The function's return type can also be updated. Again, you can pick a type arbitrarily for now.
```
s32 ov29_022E0354(s32 param_0)
```
![Screenshot 2023-08-24 at 12 05 46 AM](https://github.com/pret/pmd-sky/assets/6516839/3516536a-dece-46ff-8aac-982c049fd998)

The `cmp and `moveq` lines are now matched. `bxeq` isn't matched yet, but that's not surprising because there is no logic outside of the `if` statement yet to produce branching logic.

The next line of assembly is:
```
ldr r0, [r0]
```
The `ldr` indicates that `r0` has an address to load from. This means that `param_0` is probably a pointer.
```
s32 ov29_022E0354(s32 *param_0)
```
And now to add the load to the function body.
```
s32 param_0_value = *param_0;
```

Now for the next lines of assembly:
```
cmp r0, #0
movne r0, #1
moveq r0, #0
```
`r0` is now the dereferenced value of `param_0`. That value is compared to 0, outputting a 1 if the value is nonzero and a 0 if the value is 0.
```
s32 param_0_result;
if (param_0_value != 0)
{
    param_0_result = 1;
}
else
{
    param_0_result = 0;
}
```

The function can be cleaned up a bit. For example, the `param_1 == 0x0` would be clearer as `param_1 == NULL`. If you know what the function does in the context of game functionality, you can clean up further by naming variables. Cleanup is not strictly required as long as the function is matching, but it will help people who are reading the function you decompiled.

![Screenshot 2023-08-24 at 12 00 46 AM](https://github.com/pret/pmd-sky/assets/6516839/5d6759d4-73b3-42d4-af1a-f668c671a8f7)

### Starting with automated decompiler output
If you haven't already set up Ghidra, follow [this guide](https://www.starcubelabs.com/reverse-engineering-ds/#setting-up-a-reverse-engineering-environment) to do so. Once Ghidra is set up, choose the overlay of the function you're decompiling and find the function within the overlay. Copy the decompiler output into decomp.me as a starting point.

> ![Screenshot 2023-08-22 at 11 12 53 PM](https://github.com/pret/pmd-sky/assets/6516839/c40587da-45df-4c29-9912-6a66b9304608)
>
> Decompiled function in Ghidra

> ![Screenshot 2023-08-23 at 10 46 59 PM](https://github.com/pret/pmd-sky/assets/6516839/92edf8db-ee64-4d21-a110-c3b2c1d970b0)
>
> decomp.me with the Ghidra decompiler's output

This function is already labeled in Ghidra because of previous reverse engineering work done with [pmdsky-debug](https://github.com/UsernameFodder/pmdsky-debug). This knowledge can be helpful if present, but it won't always be there.

Ghidra uses primitive C types, but the decomp uses custom typedefs for its types, so the primitive types should be converted to the custom types. For example, `int` becomes `s32` and `bool` becomes `u8`. Also, use the macros `FALSE` and `TRUE` for booleans instead of `false` and `true`. Here's what the function looks like after cleaning up these types and macros, along with indentation and newlines.

![Screenshot 2023-08-24 at 12 02 58 AM](https://github.com/pret/pmd-sky/assets/6516839/d6bbd5ca-0d7f-4dcf-9a06-e3e0013495a4)

The function now compiles successfully, but the compiled assembly does not the target assembly. In the vast majority of cases, the automated decompiler will not produce matching output. You'll have to read the target assembly and the mismatches and see what changes can be made to the C code to possibly produce a match.

Breaking down the diff, the target assembly has the following:
```
cmp r0, #0
moveq r0, #0
bxeq lr
```
If r0 is 0, it is assigned to 0 as a return value, and the function exits.

Meanwhile, the current assembly has the following instead:
```
cmp r0, #0
beq 20
...
20: mov r0, #0
```
The logic is the same, but the `mov r0, #0` operation is at the end of the function instead of right after the `cmp`. The two branches in this function (`return *param_1 != 0` and `return FALSE`) are swapped in the assembly.

One way to change the compiled assembly is to flip the branches in the C code. Instead of this:
```
if (param_1 != (s32 *)0x0)
{
    return *param_1 != 0;
}
return FALSE;
```
Invert the `if` statement and swap the branching logic accordingly:
```
if (param_1 == (s32 *)0x0)
{
    return FALSE;
}
return *param_1 != 0;
```
![Screenshot 2023-08-24 at 12 04 19 AM](https://github.com/pret/pmd-sky/assets/6516839/36462445-f0d6-4334-adbe-6c66a81c2ef9)

That did the trick! The compiled and target assembly are now matching.

Note that not all functions will be this simple to match with automated decompiler output. Longer functions and more complicated logic give automated decompilers more trouble, and will take more tweaks and possibly large refactors to match. Some people prefer to avoid automated decompilers and stick to writing the function from scratch, and it is up to you to decide which approach you prefer.

## Inserting the decompiled function
Now that the function has been decompiled, you'll need to add it into the decomp project and remove the corresponding raw assembly code.

1. Create a `.c` in the `src` folder and a corresponding `.h` file in `include`.
    * Alternatively, if the function is at the beginning or end of the `.s` file, you may be able to add it to an existing C file. Check `main.lsf` to see which C (`.o`) file is right before/after the `.s` file.
2. Add the decompiled function to the new `.c` file, along with its corresponding header in the `.h` file.
3. Search for any externs in other files that reference the newly decompiled function. These externs can be removed and replaced with an `#include` to the new `.h` file.
4. Remove the function's assembly code from the `.s` file.
5. Split the `.s` file in two at the location where the function's assembly code was. The new `.s` file should be named according the the offset of the first function in the new file (e.g., `overlay_29_022E0378.s`). If the function you decompiled was at the beginning or end of the file, you can skip this step and step 6.
6. Split the corresponding `.inc` file (in `asm/include`) to the `.s` file you split.
7. Find the split file in `main.lsf` and add two files after it: the corresponding `.o` to the new `.c` file, and the newly split off `.s` file.
8. Run `make tidy` and `make` to ensure that the project compiles and produces a matching ROM. If the ROM doesn't match, you can compare the mismatched files with the [asmdiff tool](https://github.com/pret/pmd-sky/tree/main/tools/asmdiff) or a hex editor to troubleshoot the issue.
9. If you want to decompile more functions, repeat the decomp process by finding a new function and creating a new scratch. If you are done, make a PR to the main `pmd-sky` repo.
