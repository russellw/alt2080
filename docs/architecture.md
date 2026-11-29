# 2080 Architecture: First Draft

Status: first draft, for discussion. Every decision here is open to revision; the main open questions are collected at the end.

## Design summary

The 2080 is an 8-bit accumulator machine in the tradition of the 6502, with four main changes:

1. Zero page doubles as a register bank. Two-operand instructions work directly on zero page, so `ADC first,second` replaces `LDA first / ADC second / STA first`. There are 16-bit forms of the most common ones too.
2. X, Y and U are 16-bit pointer registers, with displacement and post-increment addressing modes and a one-byte block move.
3. A 19-bit physical address space, reached through five 3-bit segment registers that are prepended to 16-bit addresses with no addition involved.
4. `ADD #n` and `SUB #n`, which ignore the incoming carry, alongside ADC and SBC. They cover the commonest case where 6502 code needs `CLC` or `SEC`.

Everything else (status flags, zero page, page-1 stack, decimal mode, little-endian order, the general feel of the instruction set) follows the 6502 closely, because those choices turned out well.

## Technology budget

The notional launch is 1976. For comparison:

| Chip | Year | Transistors (approx.) |
|---|---|---|
| 6502 | 1975 | 3,500 |
| Z80 | 1976 | 8,500 |
| 6809 | 1978 | 9,000 |

The 2080 targets roughly 6,500 to 8,000 transistors, which puts it between the 6502 and the Z80, so it is feasible in 1976 NMOS. A rough breakdown of what it adds to a 6502-class core:

| Addition | Estimated transistors |
|---|---|
| 6502-class core (ALU, A, S, PC, P, bus interface, timing) | 3,500 |
| X and Y widened to 16 bits, a new 16-bit U, plus their bus connections | 550 |
| 16-bit incrementer/decrementer for X, Y and U (the PC already has one) | 300 |
| Five 3-bit segment registers and the 3-bit high-address multiplexer | 350 |
| Larger decode PLA (about 250 terms instead of about 130) | 1,500 |
| Temporary latches and sequencing for memory-to-memory and 16-bit operations | 700 |
| Valid flags in decimal mode, interruptible block move, misc. | 300 |
| Total | about 7,200 |

There is no multiply or divide, no barrel shifter, and no microcode ROM: like the 6502, the 2080 uses a decode PLA driving a random-logic sequencer.

## Pinout

The 2080 uses a 40-pin DIP that follows the 6502's pinout. The 6502 left pins 5, 35 and 36 unconnected; the 2080 uses them for A16, A17 and A18. Everything else matches: A0–A15, D0–D7, R/W, SYNC, RDY, IRQ, NMI, RES, the clock pins, power and ground.

## Programmer's model

| Register | Width | Purpose |
|---|---|---|
| A | 8 | Accumulator |
| X | 16 | Index/pointer register, uses segment XS |
| Y | 16 | Index/pointer register, uses segment YS |
| U | 16 | Pointer register, uses segment US |
| S | 8 | Stack pointer; the stack is always physical $00100–$001FF |
| PC | 16 | Program counter, uses segment CS |
| P | 8 | Status flags |
| CS | 3 | Code segment |
| DS | 3 | Data segment for absolute addresses |
| XS | 3 | Segment for addresses formed from X |
| YS | 3 | Segment for addresses formed from Y |
| US | 3 | Segment for addresses formed from U |

### Status register

P has the same layout as on the 6502:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Flag | N | V | 1 | B | D | I | Z | C |

B exists only in copies of P pushed on the stack, where it distinguishes BRK from a hardware interrupt. C follows the 6502 convention for subtraction: after SUB, SBC or CMP, C=1 means no borrow.

U is a lighter-weight register than X and Y. It has the two addressing modes that matter most for a pointer, `d,U` and `(U)+`, with loads, stores and pointer adjustment, but no `dd,U`, no compare and no read-modify-write modes. The name avoids a clash with the Z flag and follows the 6809's U register.

## Address space

A physical address is 19 bits: a 3-bit segment number concatenated with a 16-bit offset, giving eight 64K segments and 512K in total. There is no addition; an offset that wraps past $FFFF wraps within its segment.

The CPU chooses the segment for each bus cycle by a simple rule:

| Access | Segment |
|---|---|
| Opcode and operand fetch | CS |
| Zero page | always 0 |
| Stack | always 0 |
| Interrupt vectors | always 7 |
| Absolute address (no index register) | DS |
| Any address formed from X | XS |
| Any address formed from Y | YS |
| Any address formed from U | US |

So zero page and the stack are physical $00000–$001FF regardless of segment settings, which keeps them usable as a register bank at all times. The rule for the pointer registers applies to every mode that involves them, including `dd,X` and `JMP (dd,X)`.

Programs that do not need more than 64K of data can set DS, XS, YS and US to the same value at startup and forget about them. Segment registers only come into play when working with far data, and then the association of each pointer register with its own segment register means that a loop can read from two segments and write to a third with no segment switching.

### Reference memory map

The CPU itself fixes only segment 0 (zero page and stack) and segment 7 (vectors). The reference system design, matching the target of 256K RAM, 128K I/O and 128K ROM, is:

| Segments | Physical range | Contents |
|---|---|---|
| 0–3 | $00000–$3FFFF | RAM, 256K |
| 4–5 | $40000–$5FFFF | Memory-mapped I/O, 128K (video memory, peripheral registers) |
| 6–7 | $60000–$7FFFF | ROM, 128K (Basic, loader, vectors) |

A system with less memory can decode fewer address lines, as usual.

### Far pointers

A far pointer is three bytes in zero page: offset low, offset high, segment. `LDXF zp` loads X and XS from one in a single 2-byte instruction, and `STXF zp` stores them back; likewise for Y and U. Near pointers are just the first two bytes, loaded with `LDX zp`.

## Interrupts and reset

Vectors are in segment 7:

| Address | Vector |
|---|---|
| 7:FFFA | NMI |
| 7:FFFC | RESET |
| 7:FFFE | IRQ and BRK |

An interrupt or BRK pushes CS, PC high, PC low and P (four bytes), sets I, clears D, sets CS to 7 and loads PC from the vector. Clearing D fixes the classic 6502 bug where an interrupt handler had to clear decimal mode itself. RTI pops P, PC and CS.

The handler must save any of DS, XS, YS and US that it changes, using `SEG A,reg` and `PHA`.

Reset sets CS to 7, DS, XS, YS and US to 0, sets I, clears D, and loads PC from the reset vector. A, X, Y, U and S are undefined.

The behavior of reserved opcodes is unspecified. This saves decode logic, as on the 6502, and software must not use them, since later versions may assign them.

## Addressing modes

| Syntax | Bytes after opcode | Effective address |
|---|---|---|
| `#n` | 1 (or 2 for 16-bit) | Immediate |
| `zp` | 1 | 0:zp |
| `abs` | 2 | DS:abs |
| `d,X` | 1 | XS:(X + d), d unsigned 0–255 |
| `d,Y` | 1 | YS:(Y + d), d unsigned 0–255 |
| `(X)+` | 0 | XS:X, then X increments by 1 |
| `(Y)+` | 0 | YS:Y, then Y increments by 1 |
| `dd,X` | 2 | XS:(X + dd), dd a 16-bit displacement |
| `d,U` | 1 | US:(U + d), d unsigned 0–255 |
| `(U)+` | 0 | US:U, then U increments by 1 |
| `rel` | 1 | PC + signed offset, for branches |

`d,X` is for structures: X points to a game object or a record, and the displacement selects a field. `(X)+`, `(Y)+` and `(U)+` are for strings and copy loops; instructions using them are a single byte. `dd,X` covers the 6502's `abs,X` use, a table at a fixed address indexed by a small number in X. `0,X` is the way to write a plain `(X)`.

Zero page addresses wrap within zero page, so a 16-bit operand at $FF uses bytes $FF and $00.

There is no equivalent of the 6502's `(zp),Y`. Its role is taken by loading the pointer into X or Y with a 2-byte `LDX zp` or `LDY zp`, after which every access through it is one or two bytes.

## Instruction set

### Accumulator operations

LDA, STA, ADC, SBC, AND, ORA, EOR and CMP each have the ten modes `#n`, `zp`, `abs`, `d,X`, `d,Y`, `(X)+`, `(Y)+`, `dd,X`, `d,U` and `(U)+`. ADD and SUB have only the `#n` mode.

ADD and SUB are limited to immediate mode because of a count of real 6502 code: the Apple II Monitor, Integer BASIC, Applesoft and DOS 3.3, the C64 BASIC and KERNAL, 1541 DOS, the KIM-1 monitor, and the games Kickman, Wizard of Wor and Prince of Persia. A CLC or SEC that an ADD or SUB would absorb accounts for 0.2–1.0% of code bytes, the most in game code. 57% of those cases add or subtract an immediate operand, so `ADD #n` and `SUB #n` get most of the saving for 2 opcodes where the full set of modes would take 16. Many of the rest add zero-page values, which the 2080 does with the carry-ignoring `ADD zp,zp` or `ADDW` instead.

| Instruction | Operation | Flags |
|---|---|---|
| LDA | A := M | N Z |
| STA | M := A | none |
| ADD #n | A := A + n | N V Z C |
| ADC | A := A + M + C | N V Z C |
| SUB #n | A := A − n | N V Z C |
| SBC | A := A − M − (1 − C) | N V Z C |
| AND | A := A and M | N Z |
| ORA | A := A or M | N Z |
| EOR | A := A xor M | N Z |
| CMP | flags from A − M | N Z C |

The slot that would be `STA #n` holds `BIT #n` instead, which sets Z from A and n, as on the 65C02. `BIT zp` and `BIT abs` behave as on the 6502: Z from A and M, N and V from bits 7 and 6 of M.

### Zero-page memory-to-memory operations

These treat zero page as a register bank. The first operand is the destination. A is not affected.

| Instruction | Operation | Flags |
|---|---|---|
| MOV zp,zp / MOV zp,#n | dst := src | N Z |
| ADD zp,zp / ADD zp,#n | dst := dst + src | N V Z C |
| ADC zp,zp / ADC zp,#n | dst := dst + src + C | N V Z C |
| SUB zp,zp / SUB zp,#n | dst := dst − src | N V Z C |
| SBC zp,zp / SBC zp,#n | dst := dst − src − (1 − C) | N V Z C |
| AND zp,zp / AND zp,#n | dst := dst and src | N Z |
| ORA zp,zp / ORA zp,#n | dst := dst or src | N Z |
| EOR zp,zp / EOR zp,#n | dst := dst xor src | N Z |
| CMP zp,zp / CMP zp,#n | flags from dst − src | N Z C |
| BIT zp,zp / BIT zp,#n | Z from dst and src; N V from bits 7, 6 of dst | N V Z |

All are 3 bytes. The 16-bit forms operate on little-endian pairs in zero page. Z reflects all 16 bits, N is bit 15, and C and V come from the high byte:

| Instruction | Bytes | Operation |
|---|---|---|
| MOVW zp,zp | 3 | dst16 := src16 |
| MOVW zp,#nn | 4 | dst16 := nn |
| ADDW zp,zp | 3 | dst16 := dst16 + src16 |
| ADDW zp,#nn | 4 | dst16 := dst16 + nn |
| ADDW zp,A | 2 | dst16 := dst16 + A (zero-extended) |
| SUBW zp,zp | 3 | dst16 := dst16 − src16 |
| SUBW zp,#nn | 4 | dst16 := dst16 − nn |
| CMPW zp,zp | 3 | flags from dst16 − src16 |
| CMPW zp,#nn | 4 | flags from dst16 − nn |
| INCW zp | 2 | dst16 := dst16 + 1, sets N Z |
| DECW zp | 2 | dst16 := dst16 − 1, sets N Z |

There is no ADCW or SBCW. Arithmetic wider than 16 bits uses ADDW for the low pair and 8-bit ADC zp,zp for the rest.

### Read-modify-write operations

INC, DEC, ASL, LSR, ROL, ROR, CLR, TST, each with the modes `A`, `zp`, `abs`, `d,X`. CLR stores zero (and sets Z, clears N); TST sets N and Z from the operand without changing it. INC and DEC are not affected by decimal mode, as on the 6502.

### Index register operations

The full set exists for both X and Y:

| Instruction | Bytes | Operation | Flags |
|---|---|---|---|
| LDX #nn | 3 | X := nn | N Z |
| LDX zp | 2 | X := zp16 | N Z |
| LDX abs | 3 | X := DS:abs16 | N Z |
| STX zp | 2 | zp16 := X | none |
| STX abs | 3 | DS:abs16 := X | none |
| LDXF zp | 2 | X := zp16, XS := zp+2 | N Z (from X) |
| STXF zp | 2 | zp16 := X, zp+2 := XS | none |
| CPX #nn | 3 | flags from X − nn | N Z C |
| CPX zp | 2 | flags from X − zp16 | N Z C |
| ADX A | 1 | X := X + A (zero-extended) | none |
| ADX #s | 2 | X := X + s (signed −128..127) | none |
| INX / DEX | 1 | X := X ± 1 | N Z |
| TAX | 1 | X := A (zero-extended) | N Z |
| TXA | 1 | A := low byte of X | N Z |
| TXY | 1 | Y := X | N Z |

The Y forms are LDY, STY, LDYF, STYF, CPY, ADY, INY, DEY, TAY, TYA and TYX. ADX and ADY leave the flags alone so pointer adjustments can sit inside multi-byte arithmetic without disturbing the carry.

U has a subset: LDU ##, LDU zp, STU zp, LDUF zp, STUF zp, ADU A, ADU #s, INU, DEU, PHU and PLU, with the same encodings of operands and the same effects on flags as their X equivalents. There is no LDU abs, STU abs, CPU or transfer to or from U; moving a value between U and X or Y goes through a zero-page pair.

### Stack operations

| Instruction | Bytes | Operation |
|---|---|---|
| PHA / PLA | 1 | Push / pull A (PLA sets N Z) |
| PHP / PLP | 1 | Push / pull P |
| PHX / PLX, PHY / PLY | 1 | Push / pull a 16-bit register, high byte first, so it is little-endian in memory |
| PHW zp / PLW zp | 2 | Push / pull a zero-page pair, to save zero-page "registers" in a subroutine |
| TSX | 1 | X := $0100 + S |
| TXS | 1 | S := low byte of X |

TSX gives a real pointer into the stack, so with XS = 0, `d,X` reaches stack-frame contents directly.

### Segment register operations

`SEG` is a single opcode followed by a postbyte `ffrrrvvv`:

| ff | Assembler | Operation |
|---|---|---|
| 00 | `SEG reg,#v` | reg := v |
| 01 | `SEG reg,A` | reg := A and 7 |
| 10 | `SEG A,reg` | A := reg (zero-extended); flags unchanged |
| 11 | `SEG reg,src` | reg := src, where vvv selects src with the same coding as rrr |

rrr selects DS (000), XS (001), YS (010), US (011) or CS (100); 101–111 are reserved. CS can be read but not written by SEG; it changes only through far jumps, far calls, far returns and interrupts. The commonest use of the last form is `SEG XS,CS`, which points X at a table in the ROM the code is running from.

### Branches

All are 2 bytes: opcode and signed offset.

| Instruction | Condition |
|---|---|
| BRA | always |
| BPL / BMI | N = 0 / N = 1 |
| BVC / BVS | V = 0 / V = 1 |
| BCC / BCS | C = 0 / C = 1 |
| BNE / BEQ | Z = 0 / Z = 1 |
| BGE / BLT | N = V / N ≠ V (signed) |
| BHI / BLS | C = 1 and Z = 0 / C = 0 or Z = 1 (unsigned) |

Decrement-and-branch, which leaves the flags alone so that a loop can carry C from one iteration to the next:

| Instruction | Bytes | Operation |
|---|---|---|
| DBNZ zp,rel | 3 | Decrement zero-page byte; branch if not zero |
| DBNZ X,rel | 2 | Decrement X (16 bits); branch if not zero |
| DBNZ Y,rel | 2 | Decrement Y (16 bits); branch if not zero |

### Jumps and calls

| Instruction | Bytes | Operation |
|---|---|---|
| JMP abs | 3 | PC := abs |
| JMP (abs) | 3 | PC := DS:abs16 (no 6502 page-wrap bug) |
| JMP (dd,X) | 3 | PC := XS:(X + dd)16, for jump tables |
| JSR abs | 3 | Push PC (2 bytes); PC := abs |
| JSR (dd,X) | 3 | Push PC; PC := XS:(X + dd)16, for dispatch tables such as Basic tokens |
| RTS | 1 | Pull PC |
| JMPF s:abs | 3 | CS := s; PC := abs |
| JSRF s:abs | 3 | Push CS, PC (3 bytes); CS := s; PC := abs |
| RTSF | 1 | Pull PC, CS |
| RTI | 1 | Pull P, PC, CS |
| BRK | 2 | Software interrupt; the second byte is a signature, ignored by the CPU |

The segment number of JMPF and JSRF is encoded in the low three bits of the opcode, so a far call is the same size as a near one. That matters because calls from a program in RAM to the Basic or loader ROM are frequent.

The return address pushed by a JSR points to the next instruction, not to the last byte of the JSR as on the 6502, so RTS does not need an increment step.

### Block move

`MOVB` (1 byte) copies A bytes from XS:(X)+ to YS:(Y)+, where A = 0 means 256. At the end, X and Y point past the copied blocks and A is 0. Because X and Y have separate segments, it copies between segments, for example from RAM to video memory in the I/O segments.

It runs at two cycles per byte, the bus limit for a read and a write. The CPU checks for interrupts between bytes. If one is pending, it leaves PC pointing at the MOVB and takes the interrupt, and since A, X and Y always reflect the progress so far, the RTI resumes the copy where it stopped. Interrupt latency is therefore not affected.

Fill is done with the usual overlapping-copy trick: store the value at the first byte, then copy from there to the next byte.

### Flags and miscellaneous

CLC, SEC, CLI, SEI, CLV, CLD, SED, NOP: 1 byte each, as on the 6502.

### Decimal mode

When D is set, ADD, ADC, SUB and SBC operate in BCD, in every form, including `ADDW zp,A`: accumulator, zero-page memory-to-memory, and the 16-bit forms, which then handle four BCD digits at a time. N and Z are valid in decimal mode (unlike the NMOS 6502); V is undefined. CMP, CMPW, INC, DEC, INCW, DECW and the index register operations are always binary.

A mode was chosen over a Z80-style DAA instruction because DAA only works on A. With a mode, `ADDW score,points` works directly on a BCD score in zero page, where a DAA design would need the value to pass through A one byte at a time.

## Opcode map

The low nibble selects the column, the high nibble the row. Dashes are reserved opcodes.

The accumulator operations form a regular block. Rows 0–3 have opcode = op × 8 + mode, where the op order is LDA, STA, ADC, SBC, AND, ORA, EOR, CMP and the mode order is `#n`, `zp`, `abs`, `d,X`, `d,Y`, `(X)+`, `(Y)+`, `dd,X`. Row 4 adds the U modes, with opcode = $40 + op for `d,U` and $48 + op for `(U)+`. The read-modify-write block has the same kind of structure, with the mode order `A`, `zp`, `abs`, `d,X`. That regularity keeps the decode PLA small.

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | LDA # | LDA zp | LDA abs | LDA d,X | LDA d,Y | LDA (X)+ | LDA (Y)+ | LDA dd,X | BIT # | STA zp | STA abs | STA d,X | STA d,Y | STA (X)+ | STA (Y)+ | STA dd,X |
| 1 | ADC # | ADC zp | ADC abs | ADC d,X | ADC d,Y | ADC (X)+ | ADC (Y)+ | ADC dd,X | SBC # | SBC zp | SBC abs | SBC d,X | SBC d,Y | SBC (X)+ | SBC (Y)+ | SBC dd,X |
| 2 | AND # | AND zp | AND abs | AND d,X | AND d,Y | AND (X)+ | AND (Y)+ | AND dd,X | ORA # | ORA zp | ORA abs | ORA d,X | ORA d,Y | ORA (X)+ | ORA (Y)+ | ORA dd,X |
| 3 | EOR # | EOR zp | EOR abs | EOR d,X | EOR d,Y | EOR (X)+ | EOR (Y)+ | EOR dd,X | CMP # | CMP zp | CMP abs | CMP d,X | CMP d,Y | CMP (X)+ | CMP (Y)+ | CMP dd,X |
| 4 | LDA d,U | STA d,U | ADC d,U | SBC d,U | AND d,U | ORA d,U | EOR d,U | CMP d,U | LDA (U)+ | STA (U)+ | ADC (U)+ | SBC (U)+ | AND (U)+ | ORA (U)+ | EOR (U)+ | CMP (U)+ |
| 5 | MOV zp,zp | ADD zp,zp | ADC zp,zp | SUB zp,zp | SBC zp,zp | AND zp,zp | ORA zp,zp | EOR zp,zp | CMP zp,zp | BIT zp,zp | MOVW zp,zp | ADDW zp,zp | SUBW zp,zp | CMPW zp,zp | ADDW zp,A | INCW zp |
| 6 | MOV zp,# | ADD zp,# | ADC zp,# | SUB zp,# | SBC zp,# | AND zp,# | ORA zp,# | EOR zp,# | CMP zp,# | BIT zp,# | MOVW zp,## | ADDW zp,## | SUBW zp,## | CMPW zp,## | DECW zp | DBNZ zp,rel |
| 7 | INC A | DEC A | ASL A | LSR A | ROL A | ROR A | CLR A | TST A | INC zp | DEC zp | ASL zp | LSR zp | ROL zp | ROR zp | CLR zp | TST zp |
| 8 | INC abs | DEC abs | ASL abs | LSR abs | ROL abs | ROR abs | CLR abs | TST abs | INC d,X | DEC d,X | ASL d,X | LSR d,X | ROL d,X | ROR d,X | CLR d,X | TST d,X |
| 9 | LDX ## | LDX zp | LDX abs | STX zp | STX abs | LDXF zp | STXF zp | CPX ## | CPX zp | ADX A | ADX #s | INX | DEX | TAX | TXA | TXY |
| A | LDY ## | LDY zp | LDY abs | STY zp | STY abs | LDYF zp | STYF zp | CPY ## | CPY zp | ADY A | ADY #s | INY | DEY | TAY | TYA | TYX |
| B | PHA | PLA | PHP | PLP | PHX | PLX | PHY | PLY | PHW zp | PLW zp | TSX | TXS | SEG | MOVB | NOP | BRK |
| C | CLC | SEC | CLI | SEI | CLV | CLD | SED | BIT zp | BIT abs | ADD # | SUB # | DEU | PHU | PLU | – | – |
| D | BRA | – | BPL | BMI | BVC | BVS | BCC | BCS | BNE | BEQ | BGE | BLT | BHI | BLS | DBNZ X | DBNZ Y |
| E | JMP abs | JMP (abs) | JMP (dd,X) | JSR abs | JSR (dd,X) | RTS | RTSF | RTI | LDU ## | LDU zp | STU zp | LDUF zp | STUF zp | ADU A | ADU #s | INU |
| F | JMPF 0: | JMPF 1: | JMPF 2: | JMPF 3: | JMPF 4: | JMPF 5: | JMPF 6: | JMPF 7: | JSRF 0: | JSRF 1: | JSRF 2: | JSRF 3: | JSRF 4: | JSRF 5: | JSRF 6: | JSRF 7: |

253 opcodes are assigned and 3 are reserved ($CE, $CF, $D1).

## Timing

Like the 6502, the 2080 makes one bus access per clock and overlaps the last internal step of each instruction with the next opcode fetch. These are estimates for the draft; the cycle-by-cycle sequences have not been worked out for every instruction.

| Form | Cycles | 6502 equivalent |
|---|---|---|
| LDA # / zp / abs | 2 / 3 / 4 | same |
| LDA (X)+, STA (X)+ | 2 | – |
| LDA d,X | 4 (+1 if page crossed) | `LDA (zp),Y`: 5+ |
| LDA dd,X | 5 (+1 if page crossed) | `LDA abs,X`: 4+ |
| MOV zp,zp | 5 | LDA/STA: 6 |
| ADD zp,zp | 7 | CLC/LDA/ADC/STA: 11 |
| MOV zp,#n | 4 | LDA/STA: 5 |
| ADDW zp,zp | 9 | 20 |
| MOVW zp,#nn | 6 | 10 |
| INCW zp | 6 | INC/BNE/INC: 8 to 13 |
| LDX zp | 4 | – |
| INC zp | 5 | same |
| Branch | 2 not taken, 3 taken (+1 if page crossed) | same |
| DBNZ zp,rel | 6 taken | DEC/BNE: 8 |
| JSR abs / RTS | 6 / 5 | 6 / 6 |
| JSRF / RTSF | 7 / 6 | – |
| MOVB | 3 + 2 per byte | about 18 per byte |

The memory-to-memory forms need a modify cycle between the last read and the write, just like 6502 read-modify-write instructions. The 16-bit forms hide most of that by computing the low byte while reading the high byte of the destination and computing the high byte while writing the low.

## Examples

Byte counts and cycle counts are given as bytes/cycles. The 6502 code is the idiomatic equivalent, not a strawman.

### 16-bit addition in zero page

```
; 6502: 13 bytes, 20 cycles
    CLC
    LDA total
    ADC delta
    STA total
    LDA total+1
    ADC delta+1
    STA total+1

; 2080: 3 bytes, 9 cycles
    ADDW total,delta
```

### BCD score

```
; 6502: 15 bytes
    SED
    CLC
    LDA score
    ADC points
    STA score
    LDA score+1
    ADC points+1
    STA score+1
    CLD

; 2080: 5 bytes
    SED
    ADDW score,points
    CLD
```

### Updating a game object

X points to the object; XPOS and DX are field offsets.

```
; 6502, objects as parallel arrays indexed by X: 10 bytes, 15 cycles
    CLC
    LDA xpos,X
    ADC dx,X
    STA xpos,X

; 2080: 7 bytes, 15 cycles
    LDA DX,X
    CLC
    ADC XPOS,X
    STA XPOS,X
```

Moving on to the next object is `ADX #SIZE`, 2 bytes. This is the case that memory-to-memory forms with `d,X` operands would improve (open question 2).

### Drawing a masked sprite

Each screen byte becomes (screen AND mask) OR image, which needs three pointers. Here X points to the image, U to the mask and Y to the screen, and `cnt` is the number of bytes.

```
; 6502, counting Y down through all three buffers: 11 bytes, 26 cycles per byte
loop:
    LDA (scr),Y
    AND (mask),Y
    ORA (img),Y
    STA (scr),Y
    DEY
    BNE loop

; 2080: 8 bytes, 16 cycles per byte, and each buffer may be in its own segment
loop:
    LDA 0,Y
    AND (U)+
    ORA (X)+
    STA (Y)+
    DBNZ cnt,loop
```

### Copying a block of up to 256 bytes

```
; 6502: 11 bytes, about 18 cycles per byte
    LDY #0
loop:
    LDA (src),Y
    STA (dst),Y
    INY
    CPY #count
    BNE loop

; 2080: 7 bytes, 2 cycles per byte, and src and dst may be in different segments
    LDXF src
    LDYF dst
    LDA #count
    MOVB
```

### Skipping spaces in Basic program text

Y is the text pointer.

```
; 2080: 5 bytes
skip:
    LDA (Y)+
    CMP #' '
    BEQ skip
```

The 6502 version of this, Microsoft Basic's CHRGET, is a self-modifying routine copied into zero page, called with a 3-byte JSR at every use.

### Reading a table from the current ROM

```
; 2080: 6 bytes
    SEG XS,CS
    TAX
    LDA table,X     ; dd,X form
```

## Open questions

1. The U subset. U has `d,U` and `(U)+` for the accumulator operations, plus 11 opcodes of its own. Candidates for more, if opcode space is found, are `DBNZ U,rel`, CPU, and transfers between U and X or Y.
2. Memory-to-memory forms with `d,X` operands. `ADD XPOS,X, DX,X` would make game object updates as dense as zero-page arithmetic. It would need either a second block of opcodes or a postbyte that selects the operand modes.
3. Segment for `dd,X`. The draft uses XS, so that one rule covers every use of X. The alternative is DS, on the grounds that in `table,X` the 16-bit displacement is really an absolute address and X is an index. That would make array lookups in the main data segment work without setting XS, at the cost of a less uniform rule.
4. The opcode map is now almost full, with 3 reserved opcodes. Anything more, such as memory-to-memory `d,X` forms, Rockwell-style BBS/BBR, RST-style one-byte calls or `BSR rel`, would need a prefix byte or something taken out.
5. Exact cycle sequences, especially for the 16-bit memory-to-memory forms, which drive the size of the temporary latches and the sequencer.
