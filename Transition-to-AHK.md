In this part I will explain how the maths from before turn into a AutoHotkey code.

As you all know this library is called FastMatrix and thats where its focus lies.
I have created a single Matrix class and provided it in Matrix.ahk.
It contains all the mathematical actions for matrices and all the mathematical actions that you can use on vectors.
All actions are methods of this class and you can apply all actions to either matrices or vectors regardless if maths allows it or not.
You can create a vector by creating a matrix where either width or height is 1 - you decide whether you want them wide or high.