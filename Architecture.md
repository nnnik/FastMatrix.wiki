The fastMatrix library currently contains a single class.

***

That class named Matrix represents a single matrix or vector. 

It keeps the contents of the matrix or vector it represents in a binary buffer stored in one of its keys. The binary buffer is a 2d array of doubles. It is a [Column Major](https://en.wikipedia.org/wiki/Row-_and_column-major_order) Array.

The operations that are applied to the matrix are executed using DllCall. The DllCall functions written to perform the mathematical opertions on the matrix were coded by me and can be found in the [MCode Src](https://github.com/nnnik/FastMatrix/tree/master/MCode%20Src) folder. The MCode compiler I used was written by myself specifically for this project and can be found at https://github.com/nnnik/MCode-Ex.
It uses Visual Studio for compiling. I used Visual Studio Enterprise 2017 to compile the MCode found in the class.

The width and the height of the matrix are stored in the matrix object and not in binary but as a normal AHK integer.

The class has a secondary binary buffer that is used when a output buffer is needed while the input buffer is still in use. This enables enables all methods to output to any of the input matrices.