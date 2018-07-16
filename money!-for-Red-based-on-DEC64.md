# money! for Red based on DEC64
## Design
The money! has the following structure layout:

int32: `header`  
int32: `coefficient`    
int32: `exponent`    
int32: `value`

`header`: the money! header  
`coefficient`: the coefficient part of the DEC64 type   
`exponent`: the exponent part of the DEC64 type  
`value`: the DEC64 type combined as 24-bit coefficient and 8-bit exponent

## Limitations
Red is missing an 64-bit integers, so the DEC64 was implemented in a flexible
way.
The value consists of the 24-bit coefficient and 8-bit exponent, but the
coefficient and exponents are stored separately in the cell space, so no
memory is wasted. This has the following advantages:

The value is a `DEC32` in the range of `-8,388,608/8,388,607` and `7 decimal
digits`.
By using the `coefficient and exponents directly`, the money! is a `DEC32` in the
range of `-2,147,483,648/2,147,483,647` and `10 decimal digits`.
A switch to a DEC64 is straight forward and possible with minor changes:
coefficient, exponent and value will be changed to 64-bit integers. Future
changes to DEC128 or any coefficient/exponent bits can be made easily.

## Issues
The DEC64 code is using a lot of assembler tricks and op-codes, which are not
possible with the current implementation of Red/System.
getting the most significant bit of a value: this is needed to pack the values
for multiplication and division, to make sure the results can be stored with
a high enough precision. To use the op-codes, Red/System would need to expose
them. As an alternative for now, the msb-calculation is done with DeBruijn-sequences, which are limited to 32-bits. These limitation is because
of the lack of uint32 in Red/System. Despite the possibility to use byte-ptr!
as a uint32, its not feasible, as the algorithm relies on bit-shifting and
bit-arithmetic, which is not possible with byte-ptr! as it's nit a bitset.

Casting from float! to integer! can cause rounding errors, so a float of 1.5 could end as a value of 1.4999999999999999. This needs to be tested accordingly of it will be an issue. Floats should we created through the `[<integer> <integer>]` spec (see below).

## Implementation
The money! currently supports addition, subtraction and multiplication. Division, abs and negate is currently implemented.
The money! can take the following spec:  
to money! `[<integer> <integer>]` `; <integer> coefficient; <integer> exponent`  
to money! `<integer>`  
to money! `<char>`  
to money! `<float>`    

Under consideration, because DEC64 does not implement this:
money! `[<float> <integer>]`  

## ETA
Based on the issues and how they are approached, the mentioned functionalities can be implemented and tested until EOW.
