# 8085 Microprocessor Practical Cheat Sheet
#To run this you need GNU simulator in app in pc.

A collection of practical programs for the **Intel 8085 microprocessor**, written in 8085 assembly language. Each program is a plain text file that can be loaded into an 8085 simulator or trainer kit.

## Contents

| File | Description |
|------|-------------|
| `Intoduction to 8085 kit.txt` | Introduction to the 8085 kit and its basic operation |
| `Microprocessor simulator kit.png` | Screenshot of the simulator used for the practicals |
| `P-6-bcd-ascii.txt` | Converts a BCD number to its ASCII equivalent |
| `P5 - odd-even.txt` | Checks whether a number is odd or even |
| `p-7-small-largest.txt` | Finds the smallest or largest number in an array |
| `p8-asce-desc.txt` | Sorts an array in ascending order (bubble sort), with an option for descending order |
| `Program 1.txt` | _8-bit-Addition_ |
| `Program 2.txt` | _8-bit-Subtraction_ |
| `Program 3.txt` | _16-bit-Addition_ |
| `Program 4.txt` | _16-bit-Subtraction_ |

## Program 8: Sorting an Array

`p8-asce-desc.txt` uses bubble sort on an array stored in memory starting at `2050H`, with the array length in `2050H`.

- **Ascending order (default):** the program runs as written.
- **Descending order:** remove or comment out the `JC SKIP` instruction. The `JZ SKIP` line handles the descending case.

## Requirements

- Intel 8085 microprocessor kit, or an 8085 simulator
- Basic familiarity with 8085 instructions and memory addressing

## How to Use

1. Open the simulator or kit.
2. Load the `.txt` program into the editor.
3. Assemble the program and fix any errors reported.
4. Set the input data at the memory addresses the program expects.
5. Run the program and check the output in memory.

## Notes

- Lines after `HLT` in some files may contain documentation tables. Prefix those lines with `;` so the assembler ignores them.
- Addresses such as `2050H` and `2051H` are examples. Change them to match your kit's memory map.

## Author

**Kashish Sunar** ([@kashishsunar0309](https://github.com/kashishsunar0309))
