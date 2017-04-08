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

