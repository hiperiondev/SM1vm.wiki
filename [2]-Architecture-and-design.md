## Instruction Set Encoding
```
        +---------------------------------------------------------------+
        | F | E | D | C | B | A | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
        +---------------------------------------------------------------+
        | 1 |                    LITERAL VALUE                          |
        +---------------------------------------------------------------+
        | 0 | 0 | 0 |            BRANCH TARGET ADDRESS                  |
        +---------------------------------------------------------------+
        | 0 | 0 | 1 |            CONDITIONAL BRANCH TARGET ADDRESS      |
        +---------------------------------------------------------------+
        | 0 | 1 | 0 |            CALL TARGET ADDRESS                    |
        +---------------------------------------------------------------+
        | 0 | 1 | 1 |   ALU OPERATION   |T2N|T2R|N2T|R2P| RSTACK| DSTACK|
        +---------------------------------------------------------------+
        | F | E | D | C | B | A | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
        +---------------------------------------------------------------+
        T   : Top of data stack
        N   : Next on data stack
        PC  : Program Counter
        LITERAL VALUES : push a value onto the data stack
        CONDITIONAL    : BRANCHS pop and test the T
        CALLS          : PC+1 onto the return stack
        T2N : Move T to N
        T2R : Move T to top of return stack
        N2T : Move the new value of T (or D) to N
        R2P : Move top of return stack to PC
        RSTACK and DSTACK :
        00 = 0
        01 = +1
        10 = -1
        11 = -2 or
             extended bit (not modify stack pointers. used for alu extended operations)
             (depend on compilation flag EXTBITS)
```
##  ALU operations
```
	TOP = 0x00  : t
	SCN = 0x01  : n
	TRS = 0x02  : top of return stack
	GET = 0x03  : load from address t
	PUT = 0x04  : store n to address t
	DPL = 0x05  : double cell addition
	DML = 0x06  : double cell multiply
	AND = 0x07  : bitwise and
	BOR = 0x08  : bitwise or
	XOR = 0x09  : bitwise xor
	NEG = 0x0a  : bitwise inversion
	DEC = 0x0b  : decrement
	EQ0 = 0x0c  : equal to zero
	EQU = 0x0d  : equality test
	UCP = 0x0e  : unsigned comparison (n-t)*/
	CMP = 0x0f  : signed comparison (n<t)
	RSH = 0x10  : logical right shift
	LSH = 0x11  : logical left shift
	GSP = 0x12  : depth of stack
	GRS = 0x13  : r stack depth
	SSP = 0x14  : set stack depth
	SRP = 0x15  : set r stack depth
	REG = 0x16  : get register t (status == 0xff)
        SRG = 0x17  : set n on register t (status == 0xff)
        UMD = 0x18  : u/mod
        MOD = 0x19  : /mod
        NXT = 0x1a  : compare top and 2nd element of return stack. If not eq increment 2nd else drop top and 2nd
        GPC = 0x1b  : PC to t
        EXF = 0x1c  : execute external function
        NP0 = 0x1d  : not operation
        NP1 = 0x1e  : not operation
	BYE = 0x1f  : return
```