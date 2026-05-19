//=========================================================================
// Name & Email must be EXACTLY as in Gradescope roster!
// Name: jiachang ye
// Email: jye081@ucr.edu
// 
// Assignment name: lab7
// Lab section: Thu 3pm
// TA: Allan Knight
// 
// I hereby certify that I have not received assistance on this assignment,
// or used code, from ANY outside source other than the instruction team
// (apart from what was provided in the starter file).
//
//=========================================================================

Part1:
PC:  4 opcode: 100011 write reg addr:  0 write reg data: 00000000
PC:  8 opcode: 000000 write reg addr:  0 write reg data: xxxxxxxx
PC: 12 opcode: 101011 write reg addr:  2 write reg data: 00000056
PC: 16 opcode: 000000 write reg addr:  2 write reg data: 00000056
PC: 20 opcode: 001000 write reg addr:  3 write reg data: 00000000
PC: 24 opcode: 000000 write reg addr:  3 write reg data: 00000084
PC: 28 opcode: 000000 write reg addr:  4 write reg data: ffffffaa
PC: 32 opcode: 000000 write reg addr:  5 write reg data: 0000000c
PC: 36 opcode: 000000 write reg addr:  6 write reg data: 00000000
PC: 40 opcode: 000100 write reg addr:  7 write reg data: 00000056
PC: 44 opcode: 100011 write reg addr:  8 write reg data: ffffffa9
PC: 48 opcode: 000000 write reg addr:  6 write reg data: 00000000
PC: 52 opcode: 000000 write reg addr: 31 write reg data: 0000000c
PC: 56 opcode: 000000 write reg addr:  8 write reg data: 00000000

Part2:
Some instructions must wait for preceding instructions to complete before they can proceed with execution—for instance, the sequence lw $v0 31($zero) followed by add $v1 $v0 $v0. The add instruction must wait for the lw instruction to load data into register $v0 before it can execute; this scenario constitutes a data hazard.

Part3:
and $zero, $zero, 0