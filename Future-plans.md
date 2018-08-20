In the future I have planned

* **Speed mode**
Right now the class performs heavy debugging - even if you are completely certain that your code is working flawlessly.
So in the future I plan to add an option that will disable all the debugging and by doing so increase speed.
The speed mode will probably also disallow not using the outputMatrix parameter for actions in order to force speed by design. However that may result in problems if the code is longer and the user of the library forgets doing that.
So I also want to add a debug speed mode that helps with the transition.
* **v2 support:**
Supporting AHK v2 makes it possible for people to use the library on most modern AHK version.
AHK v2 should also be a lot faster. For that I need to change the way random works somehow.
(for details see the description of the .fillRandom method)
* **64 bit support:**
Many people use AHK 64 bit I want to enable them to work with this library.
64 bit is also faster in general. For that I have to make my MCode compiler work for 64 bit.
* **Matrix lists:**
Many of the applications that will use this library will have to deal with large amounts of data.
It makes sense to implement a special class that handles thi case. This would possibly also reduce the overhead when using methods on the whole list, rather than a single matrix.
* **Loading methods**
As of now you have to manually load data into the matrix using the `.values` property - even if data is already in the correct binary form. I will add new features to make loading faster and easier to use. Possibly by adding conversion functionality form one data type to another. One example of this being useful is loading the entire pixels of a ARGB Bitmap as a list of vectors.
* **Compiled methods/functions**
In the far future I plan to make it possible to define a calculation ahead of time and then use it easily.
This should allow the users even greater speed than Matrix Lists can achieve by completely removing AHK from the equation for large amounts of time. This could possibly find use for physical/geometrical calculations and foremost for neural networks
* **Geometrical optimization**
Perhaps I will optimize Geometrical calculations after all. Geometrical calculations use a lot of similar sized matrices and vectors and can calculate with hardware thats specifically made for that - the GPU. This would extend the libraries usefulness to complex physical calculations for real time models - e.g. Games.
* **Running code on the GPU**
It is a lot faster to run matrix multiplications on the GPU rather than the CPU. A compiled method could be compiled in a way that allows it to be run on the GPU massively increasing speed. However that requires me to learn how to do that - which is a complex topic so I cannot promise anything.