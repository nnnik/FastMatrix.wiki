The following sections will describe the methods that can be used for vectors alone according to maths. The maths methods are heavily optimized… Many of the vector methods will result in a direct number, which makes them fast and easy to deal with.

## Calculating the length of a vector
```
length := newMat.magnitude()
```
This will calculate the magnitude of a vector - which is the same as the euclidean distance.

What this does in detail: It takes every value from the vector and multiplies it by itself afterwards it sums up all the results and finally gets the square root of the sum.

This value is important for many geometrical calculations.