This is a retrocomputing project whose purpose is to design an 8-bit CPU architecture that could have been implemented with the same technology as historical architectures like the 6502, Z80 and 6809. The goal is to explore whether we can design a better architecture with the benefit of hindsight, but constrained to the same technology.
The name of the architecture is the 2080, chosen to fit historical patterns without having been already used for an actual chip.
A notional launch date for the CPU based on this architecture is 1976. Complexity should be kept within a transistor count that would be technically feasible in that year.

First, to be clear on non-goals.
If the goal were to facilitate early introduction of modern software infrastructure, like C compilers and multitasking operating systems, that would suggest implementing a simple RISC architecture, albeit bottlenecked through an 8-bit data bus.
That is not the goal.
The assumption throughout is that the CPU will be programmed in assembly language. And there will be no operating system as we know it. Just a Basic interpreter and simple program loader.
So there is no question of implementing relocatable code or a memory management unit or user and supervisor mode or anything like that.
There is also no requirement that the architecture be a good compiler target.
Also no multiply or divide instructions. They are not used often enough in this era to justify the chip area they cost.

The most important figure of merit is code density.
Performance is a close second. That is performance on software that was important on 8-bit computers, like VisiCalc and games.
Ease of programming does not matter at all. Remember, this architecture is not meant to be a compiler target. It is assumed that it will be programmed in assembly by expert programmers who are willing to put in the effort to get the best performance out of the hardware.

Some features we do want.
Zero page as in the 6502. This turned out to be a very good idea.
The stack is page 1 as in the 6502. A 256 byte stack is perfectly adequate for the kind of software that was written in this era.
BCD arithmetic. I don't care whether it is implemented as separate variants of the add and subtract instructions, or a fixup instruction as in the Z80,
or a mode as in the 6502. Whichever is more efficient will be fine.
Status flags as in the 6502.
Little endian. That's more efficient for an 8-bit microprocessor.

Double down on memory operands, at least in zero page. Typical 6502 code is full of things like
```
LDA first
ADC second
STA first
```
It would be a big win for density and speed if these sequences could be replaced with
```
ADC first, second
```
Likewise for comparing, copying values, storing immediates.
In a sense, this can be thought of as enhancing the ability to treat zero page as a secondary register bank.

We do also want some actual 16-bit index registers, of course.

The biggest difference compared to historical architectures will be the address space. With the benefit of hindsight, we know that was the biggest limit. 64K of address space ended up running out pretty much instantly. Of course this can be worked around with external bank switching hardware, but it is better if the CPU can do it.
For a concrete target, the architecture should be good at addressing 256K of RAM and 128K of ROM and 128K of memory mapped I/O. That's 19 bits of address space.
The 6502 had three unused pins in a 40 pin package, so we know we can find the three extra pins for the 19-bit address bus.
The more complex question is how to represent this architecturally.
Individual arrays and other objects will not exceed 64K, so the linear address space, including the index registers, can be 16 bits.
The rest of the address space can be handled with segment registers, slightly reminiscent of the 8086. But they are only three bits each, and they are prepended to 16-bit addresses with no addition involved.
We need at least three segment registers, one for the code segment, and at least two for data segments. Each of the two data segment registers is implicitly associated with one of the index registers. I'm open to the possibility that it might be worth adding a third data segment register, to be associated with the third index register.
Call and return instructions will probably want near and far variants as on the 8086. The far variants will push and pop three bytes instead of two.

Always use US spellings in code and documentation, unless conforming to some existing API requires the use of UK spellings.
All commits should go to the main branch.
