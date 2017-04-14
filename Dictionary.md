There are two dictionaries. One for primitives and resides in the flash or "program memory" and another one for user created words that resides in the RAM.

# Flash Dictionary

The flash dictionary is stored in a structured array. Each entry contains;
1. A name string that is null terminated.
2. A function pointer for its code.
3. Its flags.
The flags are;
* SMUDGE - marks the word as hidden from the interpreter.
* COMP_ONLY - The word is only usable during compilation.
* IMMEDIATE - The word is executed even during compilation.

 