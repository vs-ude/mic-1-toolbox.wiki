## Overview of the Model

![Model_Figure1](https://user-images.githubusercontent.com/33101574/198582494-1fb31640-8e1e-4339-b3c9-612b40572c4b.png)

The absolute memory addresses are not directly accessible in the ISA level. The IJVM instructions access the memory by indexing some pointers(SP, LV, CPP, PC). The ISA level has access to the implicit addresses to the base of these pointers for using these pointers.


## Constant Pool, Operand Stack, Local Variable Frame and Method Area
The following is an explanation of the Constant Pool, Operand Stack, Local Variable Frame and Method Area in "Structured Computer Organization" Page 160 by Andrew S. Tanenbaum.
> 1. _The constant pool._ This area cannot be written by an IJVM program
> and consists of constants, strings, and pointers to other areas of mem-
> ory that can be referenced. It is loaded when the program is brought
> into memory and not changed afterward. There is an implicit register,
> CPP, that contains the address of the first word of the constant pool.

> 2. _The Local variable frame._ For each invocation of a method, an area is
> allocated for storing variables during the lifetime of the invocation. It
> is called the local variable frame. At the beginning of this frame
> reside the parameters (also called arguments) with which the method
> was invoked. The local variable frame does not include the operand
> stack, which is separate. However, for efficiency reasons, our imple-
> mentation chooses to implement the operand stack immediately above
> the local variable frame. An implicit register contains the address of
> the first location in the local variable frame. We will call this register
> LV. The parameters passed at the invocation of the method are stored
> at the beginning of the local variable frame.

> 3. _The operand stack._ The stack frame is guaranteed not to exceed a
> certain size, computed in advance by the Java compiler. The operand
> stack space is allocated directly above the local variable frame, as 
> illustrated in Fig. 4-10. In our implementation, it is convenient to
> think of the operand stack as part of the local variable frame. In any
> case, an implicit register contains the address of the top word of the
> stack. Notice that, unlike CPP and LV, this pointer, SP, changes dur-
> ing the execution of the method as operands are pushed onto the stack
> or popped from it.

> 4. _The method area._ Finally, there is a region of memory containing the
> program, referred to as the ‘‘text’’ area in a UNIX process. An
> implicit register contains the address of the instruction to be fetched
> next. This pointer is referred to as the Program Counter, or PC.
> Unlike the other regions of memory, the method area is treated as a
> byte array.

## How the PC register works
The size of the PC register is 1 byte and it contains a byte address. 
When there is an addition or subtraction to PC the address is changed by a number of bytes, not a number of words. There is a special memory port for addressing PC on the Mic-1.
Incrementing SP by 1 and initiating a read would result in a fetch of the next word, but with PC same would result in a fetch of the next byte
Incrementing PC by 1 and initiating a read results in a fetch of the next byte.


### Sources
* "Structured Computer Organization" by Andrew S. Tanenbaum