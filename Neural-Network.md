The following functions are meant for use in neural network code. It covers activation functions and special functionality for maths used to create and work with neural networks. 

## Randomizing a matrices contents
```
newMat.fillRandom([min, max, seed])
```
This will fill a matrix with random values.
* `newMat`: The matrix that you want to fill with random values
* `min`: The smallest value that the random number generator put into the matrix
* `max`: The biggest number that the random number generator should put into the matrix
* `seed`: The seed for the random number generator

min and max should be numbers - if both are integers the random number generator will only generate round numbers - otherwise the random number generator will use floats.

The default value for min and max are -1.0 and 1.0 respectively.

seed should be a number that is used as seed for the random number generator - by default the seed is not used and is random.

At the moment this just wraps around AHKs Random command and uses it with the values property to fill the matrix with random values. That has some side effects: It is slow, makes the library incompatible with v2 and when you use the seed parameter it will change the scripts general seed and also wont try to restore it to a random value. that means that further accesses to random are not random anymore but rather results of this seed.

To fix this I plan to implement AHKs random number generator in MCode and use that MCode version to fill the matrices.
that is compatible with v2 - allows for greater control over the seed stuff without affecting AHKs own random number generator. There is another option that I have been playing with in order to create higher grade random numbers.
that is to use the RDSEED and RDRAND instructions of newer CPUs. However that excludes older Intel processors and AMD CPU models older than 2015. There has been some discussion if RDRAND and RDSEED have built in backdoors - but that doesn't matter, this is not a library meant for security. Since noone will attempt to crack it we can assume that the properties of the random instructions remain true for our library. We would loose the ability to use a randomly generated seed, however I think thats not a great cost. The performance is slightly lower than the Mersenne Twister thats used by AHK.
But the implementation is as simple as a few CPU instructions - whereas the Mersenne Twister will be a real stress test for my MCode compiler.

Randomizing a matrices content to random variables is used in neural networks when creating them.
It gives the network a random approach for solving the problem - the nework can then optimize the solution.
There are better methods for initialization available - however they will not be implemented in the layer of the FastMatrix library but rather the network itself.

## Multiply a matrix contents with another
```
outputMatrix := newMat.multiplyValues(secondMat[, outputMatrix])
```
This will multiply each value from one matrix with the values from another.
* `newMat`: one factor of the multiplication
* `secondMat`: another factor of the multiplication
* `outputMatrix`: a matrix with the result of the multiplication stored inside

What this does in detail: It takes the value x, y from newMat multiplies it with x, y from secondMat and puts the result into x, y in outputMatrix.

The result of this equation is as large as newMat and secondMat which also need to have the same size.

When passing outputMatrix as parameter, it will use the matrix object passed as outputMatrix parameter to store the result. Then: outputMatrix should be a matrix that is just as large as the result of the method. The method will not attempt resizing, but will rather fail if the size is wrong.

It seems like this should be a math function, however mathematics doesnt allow the direct multiplication of Matrices value by value and this is a special use case created by neural networks.

## Activation functions
Activation functions are run over the output of each neural network layer in order to create specific properties that are required to make neural networks work. Additionally they also always come with their derivative calculation that will be required to perform backpropagation. Note: a derivative is something mathematical describing the rate of change of a value. For example your current position is a value, your speed is its derivative and the acceleration is the derivative of the speed.

So far the only implemented activation function is sigmoid:
```
outputMatrixSigmoid := newMat.sigmoid([outputMatrixSigmoid])
outputMatrixSigmoidDerivative := outputMatrixSigmoid.sigmoidDerivative([outputMatrixSigmoidDerivative])
```
This will run the sigmoid function over a matrix and will get the derivative of the same matrix.
* `newMat`: the matrix whose sigmoid and sigmoid derivative you want to get
* `outputMatrixSigmoid`: a matrix whose contents will contain the sigmoid of newMat
* `outputMatrixSigmoidDerivative`: a matrix whose contents will contain the sigmoidDerivative of newMat

The result of both calculations will be equal to newMat. 

Calculating the sigmoid of a value is the major part of getting sigmoids derivative for that value.
Instead of making `.sigmoidDerivative` calculate that too I left out that part. In order to get the derivative of a value you will have to get its sigmoid first. For most neural networks that is not an issue since they have to get the sigmoid anyways before they calculate the derivative.

When passing outputMatrixSigmoid or outputMatrixSigmoidDerivative as parameter, it will use the matrix object passed to store the result. Then: The passed matrix object should be a matrix that is just as large as the result of the method. The method will not attempt resizing, but will rather fail if the size is wrong.