This page documents all of the system registers currently supported by KineticVM.
These registers have various special behaviors associated with them; this allows the VM to implement operations other than "move."
Note that the assembler expects the names of system registers to be prefixed with a `%`; for instance, moving `123` into the system register `OUT` is done with the instruction `123 -> %OUT`.

# Control Flow

## PC: The Program Counter
The system register `PC` contains the address of the next instruction for the VM to execute; it thus functions as the [program counter](https://en.wikipedia.org/wiki/Program_counter). By moving the address of a label into `PC`, one can implement a jump; thus `:loop_start -> %PC` jumps to the instruction labeled `loop_start`.

## SKIP_INSTR: Skip the next instruction
If a nonzero value is moved into `SKIP_INSTR`, the next instruction will not be executed. This behavior could be implemented with `PC`, but `SKIP_INSTR` makes conditional branching much simpler.

## HALT: Halt the VM
Moving a nonzero value into the `HALT` register will cause the VM to end execution immediately.

## CODE_OBJECT: The object containing the code
By default, code is stored in a memory object initialized by the VM itself. The object containing code may be moved into `CODE_OBJECT`, though this will prevent labels from working normally. (*Note:* this feature may be removed in a future version, and its use is generally discouraged.)

# I/O

## OUT: Output a number
Moving a numeric value into the OUT register will print the number to STDOUT. Currently, this is the only I/O method supported by KineticVM, though more are planned in the future.

# Memory
These instructions allow memory objects to be created and modified. Recall that each memory object is a fixed-size array of values; references to memory objects are stored as values with the "pointer" type. Conversion between pointers and integers is impossible, for memory safety reasons.

Reading or writing the `i`th value from an object `X` involves the following steps:
* Put a pointer to `X` in the `MEM_PTR` register.
* Put the value `i` in the `MEM_OFFSET` register.
* Now, one can read or write the desired value by altering the `MEM_VALUE` register.

## MEM_PTR, MEM_OFFSET, and MEM_VALUE: Read and write arbitrary objects
Reading and writing from the `MEM_VALUE` register allows one to read and write the members of an object.
Specifically, reading from the `MEM_VALUE` register will read the value at the index stored in `MEM_OFFSET` from the object stored in `MEM_PTR`; in C syntax, it reads and writes `MEM_PTR[MEM_OFFSET]`.

So, for instance, to print the second item in the object "data", one might do:
```
data -> %MEM_PTR
2 -> %MEM_OFFSET
%MEM_VALUE -> %OUT
```

## MEM_OBJECT_SIZE: Allocate new objects
Modifying the `MEM_OBJECT_SIZE` register allows one to allocate a new object. For instance, `2 -> MEM_OBJECT_SIZE` will allocate a new object of size 2 and store a pointer to this object in `MEM_PTR`.

# Arithmetic

## PRODUCT: Multiplication
The `PRODUCT` register stores the product of the value in `LHS` with the value in `RHS`; so, if one moves `2 -> %LHS` and `5 -> %RHS`, then `PRODUCT` will contain 10.

## SUM: Addition
Much like `PRODUCT`, the `SUM` register is used to obtain the results of arithmetic computations.
Specifically, the `SUM` register stores the value `LHS + RHS`. 

## NOT: Bitwise negation
The `NOT` register stores the bitwise negation of the value in `LHS`. So, if one moves `2 -> %LHS`, then `NOT` will contain `-3`. 

## LHS and RHS: Operands for arithmetic operations
The `LHS` (**L**eft-**H**and **S**ide) and `RHS` (**R**ight-**H**and **S**ide) registers supply the operands for arithmetic operations. For instance, the `SUM` register contains the sum of `LHS` and `RHS`.