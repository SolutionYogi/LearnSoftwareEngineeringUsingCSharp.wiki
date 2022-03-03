Date: 2020-07-25
The video is now available here: https://youtu.be/O6OWl98QYY4

We talked about different levels of programming languages, this is my classification, for the official generations see: https://en.wikipedia.org/wiki/Programming_language_generations

Level 0: Assembly Language (Program against a specific CPU instruction set, e.g., x86)

Level 1: C Language (Human-readable but still very close to the way CPU works)

Level 2: C++ Language (Offers the notion of a class so that you can write software using Object Oriented Programming Principles)

Level 3: C#/Java Language (Offers memory management using Garbage Collector in either JVM or CLR)



The goal of evolving languages is to let you express logic using human constructs as much as possible. 

For Level 0/1/2, the compiler will produce assembly code that OS can run directly.
For C#, the compiler will produce 'MSIL,' which can run as long as .NET runtime is present. 
 
I want to highlight the addition on why the C# compiler doesn't generate machine code directly. Let's say you have M number of languages in the .NET world, and you would like to target N number of platforms (e.g., Windows/Linux/Mac), if every compiler writes code for the target platform, you will have to write M * N compilers. By introducing MSIL, all language 'language' compilers target MSIL, and someone can write compilers from MSIL to native code so that you will end up with M + N compilers instead of M * N. 

For memory management, .NET Framework offers 'Garbage Collector.' GC is per process and not single GC per machine. 

INSERT DIAGRAM HERE on C# Code -> C# Compiler -> MSIL -> RunTime -> JIT Compiler -> Native Code. 

![MSIL](https://user-images.githubusercontent.com/62342400/156604348-ea6da407-7322-44ed-a567-bd9c26e52e4d.png)

By introducing the 'MSIL' abstraction, you can write different languages targeting the same runtime.

The original .NET Framework/runtime was designed with Windows in mind. 

.NET Core/.NET Standard is a revamp of the framework/runtime design to target multiple OS platforms. 

MSIL is now called Common Intermediate Language; it's part of Common Language Infrastructure (CLI) spec. 

See http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-335.pdf It was last updated in June 2012. 

All the new features of C# since the last update of CIL are 'Compile Time Feature/Syntatic Sugar.' 

To learn what C# compiler is doing for you, use https://sharplab.io 
