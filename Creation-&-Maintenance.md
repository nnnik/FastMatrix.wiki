Functionality for creation and maintenance is refering to features that allows you to create new matrices (from any source) or change old matrices to tackle a new problem.

## Creating a matrix
```
newMat := new Matrix(w, h)
```
This will create a new matrix object.
* `w`: the width of the new matrix in columns
* `h`: the height of the new matrix in rows
* `newMat`: the newly created matrix object

w and h should be positive integers. If they are not the method will fail and throw an error.

To create a vector instead of the matrix simply set either the width or height to 1 and the other to the legth of the vector. What you choose is up to you and changes how the vector behaves during multiplication. Keep in mind that you cannot calculate with matrices if they have the wrong width and height. If you choose to make your vectors flat or high all other vectors should be similar to avoid unnecessary transposing.

About memory usage: Each matrix will require at least w*h*8 bytes of data to store it's values. Depending on the calculations you made a second buffer is created that is just as large. This is just the data necessary to store the values that the matrix contains. The AutoHotkey matrix object itself requires additional data.

About speed: creaing a new matrix is very slow. The library is meant for creating matrices ahead of time and then reusing them in your algorithms - thats how you achieve the greatest speed.

Also avoid naming any variable `Matrix`. That will overwrite the class stored in the Matrix variable and break any code using the class.

## Cloning a matrix
```
clonedMat := newMat.clone()
```
This will clone a matrix.
* `newMat`: The matrix that you want to clone
* `clonedMat`: The resulting clone

The returned copy is *not*! a shallow copy. The newly created copy can change all of its values without affecting the original matrix.

For our current implementation of the matrix class the standard AHK clone method is enough to return a new clone of the matrix. However if that should change I will provide a new method with the same name usage and effect.

It is roughly as fast as creating a new Matrix so please do avoid it - it should be neglecteably faster though.
but this is untested and probably only a very minor gain so i would not recommend relying on this.

## Resizing a matrix
```
newMat.resize(w, h)
```
This will resize the matrix.
* `w`: the width of the new matrix in columns
* `h`: the height of the new matrix in rows
* `newMat`: the matrix that you want to resize

w and h should be positive integers. If they are not the method will fail and throw an error.

After resizing the matrix maintains any values that were set before the matrix was resized. Any value that is not present after the resizing is lost. All new values that were not visible, before the matrix has been resized, are initialized with 0.

This method is not actually that slow - it could be made pretty fast.
The only issue is that the binary storage for the values has to change in size.
Thats not really fast and cannot be faster.
In order to save at least some speed the method never decreases the size of the binary buffer and only changes the size if the buffer is larger.
I don't recommend using this method a lot in your code - once again prepare matrices in the correct size before doing your calculations.

Once again the buffer size will be at least w*h*8 bytes long. It's the same because the constructor essentially just calls this method to create a matrix with the initial size.