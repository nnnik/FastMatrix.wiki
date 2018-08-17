Now that we have finally finished the basic mathematical knowledge about the maths we can get started with practical things about our library. This section will show you how to setup the library, some general practices and finally we're going to dissect the class into smaller parts.

## Setup
In order to use this library you first need the correct AHK Version.
At the moment the following versions are known to be supported:
* AutoHotkey_L Version 1.1.29+ ANSI or Unicode x86
Sadly the x64 Version doesn't work yet due to complications in the MCode Compiler that I built for this library.
AutoHotkey_H might also work but i havent tested it yet.
v2 support shouldn't be that difficult to implement so look forward to that.

After that you will need the file from the library.
The necessary files are Matrix.ahk, MatrixMCode.ahk and MCodeEx.ahk.
Matrix.ahk contains the class that you are going to use later on.
MatrixMCode.ahk contains the Machine Code that will be used for the fast calculations in the class.
MCodeEx.ahk contains the MCode function to turn the Machine Code from before into executeable code.

After you have those files you just need to put these files somewhere you can use.
After that you just need to include Matrix.ahk in your project and you are ready to go.

## General Practices
In this class most actions are heavily optimized for speed so I generally use different techniques than I would normally to create more useable code. While thats the case I did not neglect useability.

At the moment every method performs heavy error checking to prevent you from making mistakes when developing your application. That costs a decent amount of resources. I will probably add an option to disable those checks.
Even then I will recommend everyone to develop their programs using the "debug mode" first and then disable debugging once they are certain that their program is correct.

Every math operation that results in a different Matrix returns a new Matrix Object. That costs a lot of speed and goes against the ideas of this library. Therefore these operations have a second parameter that allows you to define an existing Matrix Object as output. This outputMatrix parameter can be any Matrix that has the same size as the result of the calculation. Resizing is not attempted for the outputMatrix parameter as that would cost a lot of speed.
The outputMatrix can even be any of the inputs. The speed mode will probably require 

As of now there is no fast way to load data or save it. I will add fast loading for binary data at a later date. Generally turning the Matrix Objects into strings, arrays or even accessing single values using native AHK is not fast.
I will not add optimization for it and it's possible that these features won't be present in the upcoming speed mode.

## Dissection

The class can be split up into several parts. In this part Im going to present all of the parts that I thought of and will present them and list their methods. I would like to keep this list updated but I will probably forget about it - so don't take it as a complete list.

The first part of the class is the one that allows AutoHotkey to create an maintain the class.
The constructor and the resize method and the clone method are part of this. While you can resize by itself I don't really see a need to.
And you will probably never need to call the constructor yourself.  They have one thing in common and that is they are not that fast.

The next part is the part that allows you to view and access and change the Matrix values in native AHK.
The values property and the ToString method belong to this. they are very slow and their main purpose is debugging.
Sadly as of yet there is no other way to insert data than the values property. These additions will come at a later date.

This is followed by the maths part that is for both matrices and vectors.
The math methods are generally a lot faster and all have an outputMatrix parameter (as discussed above).
The methods that are used for both matrices and vectors according to mathematics are limited to add, subtract and multiplyByFactor.
Im tempted to put the transpose method here since we view our vectors as matrices with a specific size and therefore they can be rotated - however I decided against it.

For matrices we have the whole multiplication methods - multiply, multiplyTransposed and multiplyTransposed2.
Additionally we also have the transposed method that will rotate the Matrix along its diagonal line.
All of these methods are also useful for vectors since we think of our vectors as matrices.

The only special method we have for vectors is magnitude. I have not really added a lot of vector specific actions yet. I will do so at a later date.

Finally we get to the part that is specific for neural networks.
The fillRandom, multiplyValues and sigmoid/sigmoidDerivative method are part of this group.
These methods are required to create neural networks. The fillRandom method is used to create a new network layer.
The multiplyValues method might be useful in general even for other stuff however normal maths doesn't permit it so it's here and not in the maths part. sigmoid is a so called activation function - I will add more later on. Neural netwoks also 
always require the derivative of the function alongside the activation function and thats what sigmoid derivative is.

So far I have not added any unique features for geometry calculation and I don't really have any plans to optimize this class for geometry since that is different from neural networks. However I might add one or 2 things to showcase some examples.