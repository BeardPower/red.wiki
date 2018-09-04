# DEC64 - The Good, the Bad and the Ugly

Financial data relies on correct numbers and arithmetic. The issue with current data-types like float is that float arithmetic does not give us reliable and unaltered results which we need for the financial sector. Therefore we needed to come up with a solution which offers such a prerequisite. There are some systems which are good candidates, and we decided to implement DEC64 as a Proof of Concept for the money! data-type in Red. Because of the current limitations of Red / Red/System, the implementation is not DEC64, but DEC32 (24-bit coefficient; 8-bit exponent).

## The Good
DEC64 offers a variety of advantages, namely:
- It's easy to understand, as it's using a coefficient and an exponent to represent a number.
- Scaling a number (increasing/decreasing significance) is easy to implement
- Arithmetic is fast, and there is a lot of space for optimization
- Extension to more extensive bits is straightforward, and only range definitions need to be altered
- String representation of a DEC64 is easy to implement.

## The Bad
As with every solution, DEC64 also comes with some disadvantages, which are mostly caused by the limitations of Red / Red/System and not so much of the DEC64 system itself.
Red and Red/System are currently limited to a 32-bit architecture, which means that it does not support 64-bit data-types yet. Another limitation is the absence of unsigned integer types. Therefore byte-ptr!, which are unsigned integer, have to be used as a work-around, whenever there is a need to mimic unsigned integers by type-casting between byte-ptr! and integer (signed int32).
The following points were caused mostly by the limits of the Red compiler (marked as such with):
- DEC32 has a limited range and significance (the maximum fractional digits is 7, compared to 17 for DEC64); limitation of Red.
- The reference implementation is relying on many assembler tricks and hardware features (e.g., imul/idviv, which use register-pairs to store its result)
- The reference implementation is not necessarily portable, because of the different characteristics and behavior of the various platforms
- The reference implementation could increase the significance of the results, by scaling not only the left-hand-side but also the right-hand-side in some cases, but this is not implemented.

## The Ugly
We have learned that DEC64 offers excellent flexibility, good performance and ease of implementation, but unfortunately, it also has some sub-optimal specifics. Those are:
- To create an auto-test-generator, you need to implement DEC64 for this generator, as DEC64 has specific rounding behavior, which depends on the coefficient and exponent of a specific value. E.g., dividing one by 3e0 does not give the same result as dividing one by 30000000e-7. This result is caused by the necessity of the values to be scaled. Depending on the bits (DEC64/DEC32), the values can lose significance.
- The outcome of an arithmetic action (add, sub, mul, div, ...) can differ significantly to the expectation of the user. To understand this, a user needs to know how the DEC64/32 works internally. E.g. values are rounded to the next more significant value multiplied by the power of ten: 8388607 + 1 would result in 8388610. This behavior can be confusing at first.
- DEC64 relies to heavily on the underlying hardware features (register pairs for specific assembler instructions), which makes it difficult to be portable.

## Implemenation details

The spec with float! and integer (to money! float!; to money! integer!) have the following limits:
- Both can only store int24 as the biggest number/smallest number. This is because the converted value will be stored in an integer!, which stores a 24-bit coefficient in a 32-bit signed integer.
- The second mode of the implementation can store a 32-bit value, which usage would need to be discussed. A radix implementation would also enable to use 64-bit arithmetic on a 32-bit architecture.
- The spec with a block (to money! [integer! integer!]) stores a 24-bit coefficient and a 8-bit exponent in a 32-bit integer, so the coefficient has a minimum/maximum of 24-bits and the exponent has a minimum/maximum of 8-bits. The second mode if the implementation can store a 32-bit coefficient,
The max. pos/neg value is 2^24E127/-2^24E127 and the min. pos/neg value is 2^24E-127/-2^24E-127. E-128 is reserved for NaN (Not a Number).

By assigning a float! value (0.1 + 0.1 + 0.1) will create a money! type and adds the float values to it. The ranges described above apply.

Add/Sub/Mul/Div/Not/Negate/Absolute are implemented as well as the comparison actions for <, <=, >, >=, =, == and <>
The transcoder/tokenizer creates money! values like the following:
char! integer! and float! are converted to an integer! coefficient and an integer! exponent. It will try to scale the values as best as possible and the ranges are not limited to pure integer! ranges. The block spec takes an integer! coefficient and an integer! exponent directly.

There are two modes:
Mode 1: a 24-bit coefficient and an 8-bit exponent stored in a 32-bit integer!
Mode 2: a 32-bit coefficient and a 32-bit exponent stored in two separate 32-bit integer!.

DEC64 and even higher ranges and decimal digits can easily be achieved by changing the underlying value types. The implementation is very flexible and does not need to be changed besides the bit-ranges for power-of-two and significance comparisons.

char!, integer! and float! on the lhs are not implemented yet. This needs some discussion about how it's done best.

The implementation uses integer!, which is a signed int32. byte-ptr! is an unsigned int32 so it would enable higher ranges and more precision, but the interfaces would need to be changed to byte-ptr!. byte-ptr! is used for calculating the MSB of an integer! value, but is currently limited to 32-bit values. The MSB calculation relies on software based on 32-bit DeBruijn-Sequences.

64-bit support is missing, so the implementation is currently a DEC32.

The original Design only differs to the Red/System implementation in its bit-size: 32-bit vs. 64-bits and the limitation of scaling the results of a multiplication/division because Red/System does not offer inline assembler for using imul/idiv (using register pairs). Apart from that, it's the same implementation.

## Conclusion
DEC64 has some peculiarities, a developer/user has to be aware of. Once these are well understood, DEC64 offers a fast and flexible solution for decimal integer arithmetic.
Once Red / Red/System will support 64-bit architectures a lot of the issues described above will vanish. Those include a lack of significance, value ranges, and optimizations.