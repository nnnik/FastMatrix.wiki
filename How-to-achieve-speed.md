This section will cover techniques and knowledge gained from developing and testing the library regarding the question "How to achieve speed with it".
Currently this library is not that fast and I will optimize many things in the future - so the things here will change.
Regardless I want to share the experience I have collected so far:

* The Machine code is extremly fast - it could be faster if we switch to 64 bit - however its not something that is making this library significantly slower.
* Most of the overhead stems from using the library in AutoHotkey - it's mainly object accesses that slow it down - I will try to reduce them at a later date but for now you are stuck with them (theres a reason that Im using objects in this library and it will pay out in the long run)
* The biggest hit to performance is taken when AHK has to create a new Matrix Object for each calculation.
* Resizing is pretty slow
* Another minor hit to performance happens when the matrix object switches buffers when outputting to itself during an method mentioned in [Math II: Matrices](https://github.com/nnnik/FastMatrix/wiki/Math-II:-Matrices)

Generally:
* Use the outputMatrix parameter for your calculations. Create the matrix objects required for that ahead of time and reuse them.
* Avoid any unecessary options - especially resize and transpose
* Debugging should be done ahead of time - things like `try` are completely uneccessary for a working calculation - if the calculation is not working speed is of no concern
* When using methods from [Math II: Matrices](https://github.com/nnnik/FastMatrix/wiki/Math-II:-Matrices) it might be worth checking if you can output to a different matrix than any of the inputs - creating a new matrix is still a lot slower though.

For more information read the comments I left in the [Benchmarks](https://github.com/nnnik/FastMatrix/tree/master/benchmarks).