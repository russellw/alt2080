# 2080

The 2080 is an 8-bit CPU architecture designed with hindsight, as if for a 1976 launch alongside the 6502, Z80 and 6809. The question it explores is whether, knowing how 8-bit computers were actually used, a better architecture could have been built with the same technology: the same NMOS process, a transistor budget no larger than the Z80's, and a 40-pin package.

The specification is in [docs/architecture.md](docs/architecture.md). It is a first draft and still changing.

## Goals

The 2080 is meant to be programmed in assembly language by experts, running software like Basic interpreters, spreadsheets and games, with no operating system beyond a simple program loader. The figures of merit, in order, are:

1. Code density.
2. Performance on that kind of software.

Ease of programming, compiler friendliness and operating-system support are deliberately not goals. There is no multiply or divide, no memory management and no supervisor mode.

## Highlights

- 6502 heritage: zero page, the stack in page 1, 6502-style status flags, decimal mode, little-endian.
- Zero page as a register bank. Two-operand memory-to-memory instructions such as `ADC first,second` replace the 6502's `LDA / ADC / STA`, and there are 16-bit forms such as `ADDW`.
- Three 16-bit pointer registers, X, Y and U, with displacement and post-increment addressing, and a one-byte interruptible block move.
- A 19-bit address space (512K), enough for 256K of RAM, 128K of ROM and 128K of memory-mapped I/O. Five 3-bit segment registers are prepended to 16-bit addresses with no addition, and far calls are the same size as near ones.
- An estimated 7,200 transistors, between the 6502 and the Z80, in a 6502-style 40-pin pinout that uses the 6502's three unconnected pins for the extra address lines.

## Example

Adding two 16-bit values in zero page:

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

## License

MIT; see [LICENSE](LICENSE).
