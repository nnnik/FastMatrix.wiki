In this section I'm going to discuss methods that are meant for matrices only according to mathematics. Since the vectors of this library are just flat or thin matrices all these methods are also used for vectors too.

The speed of all math methods is highly optimized and I will continue to add features to achieve even more speed for these methods.

The matrix methods do have one major problem though. They need to overwrite values in the output that are still required as input - that means the method has to take extra steps when the outputmatrix is equal to any of the inputs.
It will have to create a second buffer and set this buffer as the main buffer and redirect the output to it.
After this is done it will not make an attempt to delete the old input buffer it had. 
Once the next operation requires such a new buffer, the methods will then use that old input buffer, set the proper size and set it back as main buffer. This essentially doubles the size of the matrix object in memory and almost halves the speed - you should try to avoid doing this. I might add further optimizations to this later on, but for now it's just not fast.

## Transposing a matrix
```
outputMatrix := newMat.transpose([outputMatrix])
```
This will transpose a matrix.
* `newMat`: the matrix that you want to transpose
* `outputMatrix`: the transposed matrix

Transposing essentially just rotates a matrix among a diagonal line that goes from the upper left corner to the lower right corner at 45°:

![Transpose a matrix image](https://www.thecrazyprogrammer.com/wp-content/uploads/2015/04/Java-Program-to-Find-Transpose-of-Matrix.jpg)

The result of the equation is as high as newMat wide is and is as wide as newMat high is.

When passing outputMatrix as parameter, it will use the matrix object passed as outputMatrix parameter to store the result. Then: outputMatrix should be a matrix that is just as large as the result of the method. The method will not attempt resizing, but will rather fail if the size is wrong.

Since the result has this specific size depending on newMat, outputMatrix can only be equal to newMat when the width and height of the matrix have the same value.

In many calculations transposing can be avoided - and you should do that.

Normally this is only a method for matrices but it will work for our vectors as well.

## Multiplying matrices
```
outputMatrix := newMat.multiply(secondMat[, outputMatrix])
```
This will perform a matrix multiplication.
* `newMat`: The first factor of the matrix multiplication
* `secondMat`: The second factor of the matrix multiplaction
* `outputMatrix`: The result of the multiplication

What this does in detail explained: The value x, y of the result is the result of combining, the row y from newMat with the column x from secondMat. To combine these you take the first value of the column and multiply it with the first value of the row. The same will be done with the second value of the row and the second value of the column and so on and so on until all values from the row and the column have been multiplied with their corresponding value. Finally the results of the multiplications are added together and result in the value x, y of the resulting matrix.

secondMat needs to be as high as newMat wide is. Otherwise the method will fail.

The result of the equation will be as high as newMat and as wide as secondMat.

When passing outputMatrix as parameter, it will use the matrix object passed as outputMatrix parameter to store the result. Then: outputMatrix should be a matrix that is just as large as the result of the method. The method will not attempt resizing, but will rather fail if the size is wrong.

***

```
outputMatrix := newMat.multiplyTransposed(secondMat[, outputMatrix])
```
This will transpose a matrix and then multiply it by another.
* `newMat`: First factor - the one that will be transposed
* `secondMat`: Second factor of the multiplication
* `outputMatrix`: The result of the multiplication

This does the same as the multiplication above, but transposes newMat before the calculation. Essentially it's just:
```
outputMatrix := newMat.transpose().multiply(secondMat[, outputMatrix])
```
The multiplyTransposed method avoids having to really do the action of transposing, simply by accessing the matrix as if it were transposed during its calculation. This lets you avoid doing unnecessary transposing.

In theory it should be faster than doing the normal multiplication - due to better caching - however thats neglecteable when compared to the overhead added by AHK.

The result of this equation will be as high as newMat wide is and as wide as secondMat.

secondMat and newMat need to have the same height in order to make this method work.

What this does in detail explained: The value x, y of the result is the result of combining, the column y from newMat with the column x from secondMat. To combine these columns the first value of each column is multiplied. The same will be done with the second value of the columns and the third and so on and so on. Finally the results of the multiplications are added together and result in the value x, y of the resulting matrix.

When passing outputMatrix as parameter, it will… (I guess you know it by now).

***

```
outputMatrix := newMat.multiplyTransposed2(secondMat[, outputMatrix])
```
This will multiply a matrix by a transposed matrix.
* `newMat`: The first factor of the multiplication
* `secondMat`: The second factor of the multiplication - the one that will be transposed
* `outputMatrix`: The result of the multiplication

This does the same as the first multiplication from above but transposes secondMat before using it in the calculation. Essentially it's just:
```
outputMatrix := newMat.multiply(secondMat.transpose()[, outputMatrix])
```
The multiplyTransposed2 method avoids having to really do the action of transposing, simply by accessing the matrix as if it were transposed during its calculation. This lets you avoid doing unnecessary transposing.

In theory it should be slower than the normal multiply and multiplyTransposed method. But it's still a lot  faster than transposing (potentially twice as fast) and then multiplying.

The result of this equation will be as high as newMat and as wide as secondMat high is.

secondMat and newMat need to have the same width in order to make this method work.

What this does in detail explained: The value x, y of the result is the result of combining, the row y from newMat with the row x from secondMat. To combine these rows the first value of each row is multiplied with the others. The same will be done with the second value of the rows and the third and so on and so on. Finally the results of the multiplications are added together and result in the value x, y of the resulting matrix.

When passing outputMatrix as parameter, it will… (I guess you know it by now).