The Matrix library is a library which focuses on implementing Matrices which stem from Linear Algebraics.
I recommend getting some basic knowledge about Linear Algebraics if you want to continue programming since it appears in many applications (mostly the cool stuff like games). On this page I have compiled the knowledge I consider basic and necessary to properly use this library.

# Linear Algebraics
Linear Algebraics is a mathematical field which focuses on calculating with multi-dimensional values and formulas.
Multi-dimensional values and formulas might sound strange at first but take a pixel on the screen as an example - 
it has an x and a y coordinate. It's multi-dimensional.
Linear Algebraics is used for calculating with those coordinates and other similar values. Its main application is geometry.

There are special notations and constructs within the field that help visualizing and understanding the calculations.
For us the Vector and the Matrix are the ones we care about.

## Vectors - Points and more…
Vectors are the combination of multiple coordinates in a single column like:

![A vector in its notation](https://wikimedia.org/api/rest_v1/media/math/render/svg/6410550c35891a5930c4f399d9376499cb2241ec)

Vectors can be used to represent the coordinates of points. A vector to describe the coordinate of a Pixel on the screen could look like this:

![X and Y in a single column after another](https://latex.codecogs.com/gif.latex?%5Cbinom%7Bx%7D%7By%7D)

It's easy to think of vectors as points but they are more than that. Points are only points and **Vectors are offsets**.
Rather than pointing at a specific place vectors describe how much you have to move from the current position in order to reach them. This gives us a lot more freedom. When we use Vectors to describe points we essentially write down how much you have to go from our 0-Point to get to this specific point.

In AHK pixel coordinates have different CoordModes. If you think of the coordinate as a vector and the modes different 0-Points it will get easier to understand what is happening. 

Vectors can be used to describe several other things. If we take the old Physical Formula:

![The physical formula for acceleration](https://latex.codecogs.com/gif.latex?s%20%3D%20s_%7B0%7D&plus;v_%7B0%7D*t&plus;%5Cfrac%7B1%7D%7B2%7D*a*t%5E%7B2%7D)

and replace all the parts of it that represent positions or directions then we can calculate physical movement.
For those of you that might not know. This is the physical formula that lets you calculate the position of something at a specific time depending on acceleration and current position and velocity.
You could use this to create game physics or physics in general.

I will go over the exact calculation you can do with vectors in a different part of the wiki.
You will be able to find it here if I ever create it.

Vectors can describe all kinds of movements but they cannot describe rotation or similar things - it's just movement.
So for rotation we need something new. And they came up with Matrices.

## Rotations

Before we go into matrices I would like to discuss the rules of rotations.
Imagine we have 2 vectors describing 2 points:
![The points x and y](https://latex.codecogs.com/gif.latex?x%3D%5Cbinom%7B1%7D%7B0%7D%2Cy%3D%5Cbinom%7B0%7D%7B1%7D)
As you might have noticed those are special points. x goes 1 unit in x direction and y goes 1 in y direction.
If we want to rotate them by let's say 45° degrees where would they end up?


## The Matrix - Rotation and more…

Matrices are the thing this library revolves around. A Matrix is very similar to a vector in many ways.
It's notation is a little different. Rather than having only one column it has multiple columns.

![A matrix in mathematical notation](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Matrix.svg/224px-Matrix.svg.png)

It's most important use is probably beingmultiplied by a vector or another matrix.
Multiplying a vector with it will result in a new vector. Multiplying it with a matrix will result in a new matrix.

I think that I should explain vector * matrix multiplication calculation right here:

![Matrix m multiplied by vector u resulting in vector v - in mathematical notation](https://latex.codecogs.com/gif.latex?m*%5Cvec%7Bu%7D%3D%5Cvec%7Bv%7D)

Here a Matrix m is multiplied by the vector u resulting in the vector v. When multiplying matrices order matters.
So our vector needs to be written after the matrix.

The second thing that matters is height and width. The vector u needs to be as high as the matrix m wide is. And the resulting vector v will be as high as the matrix m wide is.

