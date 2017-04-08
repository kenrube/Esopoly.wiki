[**Malbolge**](http://esolangs.org/wiki/Malbolge) is a unique programming language. Thanks to the series "Elementary" it got a lot of fame. Fame of the language, write something on which can only true-hackers, and those are high. What is most interesting is the almost truth. Not about high, about hackers. Since its creating in 1998, in it's written well, if a couple dozens of programs, and those mostly created not manually, but generated.

Cause? Read the [specification](http://www.lscheffer.com/malbolge_spec.html), read the [interpreter](http://www.lscheffer.com/malbolge_interp.html) and choose any one to taste:
 - the code simultaneously acts as data for its execution
 - the result of the execution of the instruction depends not only on its purpose, but also on the position in the source code
 - in the language there are no conditional branch operations completely, which makes it impossible to arbitrarily move around the program source code
 - after executing the instruction, it is encrypted, which makes it extremely difficult to reuse it
 - And other small joys like working with ternary numbers.

Please see the links above, since I will not explain the basics of the language, and the further solution is entirely based on this foundation. I only note that where the specification and its implementation in the interpreter (from the author himself, Ben Olmsted) differ, the interpreter is considered correct. For example, the character is printed with the `<`, and not `/`.

Look at the `Hello world` source code in [Wiki](https://en.wikipedia.org/wiki/Malbolge#Hello.2C_World.21). It's creepy, isn't it? In appearance, a completely chaotic conglomeration of symbols, formed incomprehensibly by what rules. In fact, it looks so because obfuscated. The unobfuscated version (also called the *normalized source code*) consists of only a set of language instructions (`j`,`i`,`*`,`p`,`<`,`/`,`v`,`o`), and possibly also whitespace characters, which will be ignored by the interpreter.

So, our goal is to print `Malbolge program`.

As it follows from the specification, for the output of the symbol for printing there corresponds the instruction `<`, which interprets the value in the register `A` (*accumulator*), as the code of the ASCII-symbol. ASCII is an 8-bit encoding, that is, it contains 256 characters. If value in `A` is greater than 256, the symbol code is the remainder of dividing it by the table size: `[A] mod 256`.

Our task is to form the necessary value. In the arsenal of the language, there are 2 instructions that affect the value in `A`: `*` and `p`. Let's take a closer look at them.

The algorithm of the instruction `*`:
 1. Convert the value in memory at address `D` into a 10-bit ternary number. Suppose that the source code at position `D` (and since when you load the program into memory it is mapped directly, then at address `D` in memory) is the symbol `~`. We look at the ASCII table, find out that the symbol code is 126. Convert to a ternary number: 11200. Adding zeros on the left to 10 digits: 0000011200.
 2. Rotates the digits in a number 1 to the right, i.e., the first becomes the second, the second becomes the third, ... the latter becomes the first. 0000011200 => 0000001120.
 3. Write the resulting value to the memory location at address `D`, replacing the old value with it. Then the new value from `D` is copied to register `A`. If we wanted to display the contents of `A` on the screen, what would we get? Convert 0000001120 to the decimal number: 0000001120 => 42 (the value is less than 256, so you do not need to take anything modulo). The symbol #42 in ASCII is `*`. It would have been printed.

The algorithm of the instruction `p` is exactly the same, with one exception: instead of the result of a cyclic shift in `D`, the result of applying the `Crazy` ternary operation proposed by the author to `[D]` and `[A]` is recorded.

It would seem that everything is simple and the algorithm for the generation of any required value is in our pocket, but it was not there. Two of the three registers, `C` and `D`, act as pointers: the first refers to the current instruction, the second to the current position with the data. And when the program is loaded into memory, both registers are initialized to zero. That is, when the program is running, any instruction immediately acts data for its execution.

Let's consider a small example. Let it be the simplest program:
```
*<v
```
or in an unnormalized form
```Malbolge
'bO
```
Let's follow the first instruction:
 1. ASCII-code `'` is 39. We translate it to a 10-bit ternary number: 0000001110.
 2. Cyclic shift to the right: 0000000111.
 3. Convert back to decimal: 13. This is a non-graphical character, so the `<` instruction won't print anything on the screen.

