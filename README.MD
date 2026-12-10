Numpy introductions 
What is Numpy
Why do we use numpy
Numpy vs python list
Installing numpy 
Importing Numpy
Creating numpy arrays

SECTION A THEORY QUESTIONS
Question 1: What is NumPy?

Your answer is correct. Improved version:

NumPy is one of the most important Python libraries used for numerical computing, scientific computing, data analysis, and machine learning. It provides powerful multidimensional arrays and mathematical functions.

Question 2: What is the full meaning of NumPy?
Question 2: What is the full meaning of NumPy?
Correct
NumPy stands for Numerical Python.

Question 3: Why do Data Scientists use NumPy?

Your answer is correct. Improved version:

Data Scientists use NumPy because:
1. It provides efficient numerical computations.
2. It supports multidimensional arrays.
3. It offers vectorized mathematical operations.
4. It provides efficient memory usage for numerical data.
5. It supports statistical and scientific calculations.
Question 4: Difference between Python List and NumPy Array

Your answer needs more explanation.

Correct answer:

A Python List is a built-in Python data structure used to store multiple values, including different data types.

A NumPy Array is a data structure provided by the NumPy library, designed for efficient numerical computations and multidimensional data operations.
Question 5: What is the purpose of import numpy as np?

Correct answer:

import numpy as np is used to import the NumPy library into a Python program and assign it a short alias called np.

Question 6: What is a NumPy Array?

Your answer is partially correct.
Correct answer:

A NumPy Array is a multidimensional data structure used to store and process numerical values efficiently.

It can have:
- 1 Dimension (1D)
- 2 Dimensions (2D)
- 3 Dimensions (3D)
- Higher dimensions

Question 7: What is Vectorization in NumPy?

Your answer: "Vectorisation used to get matrix on numpy arrays."

This is incorrect.

Correct answer:

Vectorization is the process of performing operations on entire NumPy arrays without explicitly writing Python loops.

Day 2
Today's learning objectives:
1. 1D Arrays
2. 2D Arrays
3. 3D Arrays
4. np.zeros()
5. np.ones()
6. np.arange()
7. np.linspace()
8. np.full()

Day 2 Assignment
What is One-Dimensional Array: is an array that store element in a single dimension
What is Two-Dimensional Array: is an array that store element in a multiple dimension in a single row and columns
What is Three-Dimensional Arrays: is an array that contain multiple of 2D arrays stacked together.
What is the diff b/w np.zeros() and np.ones(): 
np.zeros() is used to create an array filled with zeros while np.ones() is used to create an array filled with ones()
What is the purpose of np.arrange(): is used to generate evenly spaced value within specified interval using a given step size
What is the diff b/w np.arrange() and np.linspace(): np.linspace is used to generate a specified number of evenly space values b/w a start and end value while np.arrange() is used to generate evenly spaced value within specified interval using a given step size
What is the purpose of np.full(): the purpose of np.full() is used to create array filled with a specified value

Day 4 learning objectives
-> Array Indexing
-> Negative Indexing
-> 2D Array Indexing
-> Array Slicing
-> Selecting Row and Columns
-> Boolena Indexing

Lesson 1 – Array Indexing
What is Array Indexing?
Array Indexing is the process of accessing individual elements from an array using their index positions.

A Hausa: Indexing yana nufin zaɓar wani element daga cikin array ta amfani da position ɗinsa.

Lesson 2 – Negative Indexing
What is Negative Indexing?
Negative Indexing is used to access array elements starting from the end of the array.

A Hausa: Maimakon fara counting daga hagu, za mu fara daga ƙarshen array.

Lesson 3 – 2D Array Indexing
A nan za mu koyi yadda ake zaɓar elements daga rows da columns.

Lesson 4 – Array Slicing
What is Array Slicing?
Array Slicing is the process of extracting a portion or section of an array.

A Hausa: Slicing yana nufin cire wasu values daga cikin array ba tare da ɗaukar dukkan array ɗin ba.
array[start:stop:step]

-> start = Where slicing begins.
-> stop = Where slicing ends (exclusive).
-> step = The interval between selected elements.

Lesson 5 – Selecting Rows and Columns
Wannan yana da amfani sosai wajen Data Analysis.
Let's use this dataset:

Lesson 6 – Boolean Indexing
Important for Data Analysis and ML
What is Boolean Indexing?
Boolean Indexing is a technique used to select array elements based on conditions that return True or False.

A Hausa: Za mu iya zaɓar values bisa wani condition da muka ƙayyade.

11. all are the same because they give the same output
12. And is used when both condition became True while OR are used when atleast one condition is True

Day 5
-> learning objectives
1. reshape()
2. flatten()
3. ravel()
4. transpose()
5. resize()
6. concatenate()
7. vstack() and hstack()

Lesson 1 – reshape()
What is reshape()?

reshape() is a NumPy method used to change the shape of an array without changing its data.

A Hausa: Yana ba mu damar sauya tsarin array daga wani shape zuwa wani, ba tare da canza values ɗin da ke cikinsa ba.

Lesson 2 – flatten()
What is flatten()?

flatten() is used to convert a multidimensional array into a one-dimensional array.

A Hausa: Yana mayar da 2D ko 3D array zuwa 1D array.

Lesson 3 – ravel()
What is ravel()?

ravel() is used to convert a multidimensional array into a one-dimensional array.

Aiki ɗinsa yana kama da flatten(), amma akwai bambanci mai muhimmanci.

Lesson 4 – transpose()
What is transpose()?

transpose() is used to interchange the rows and columns of an array.

A Hausa: Yana juya rows zuwa columns, sannan columns zuwa rows.
Real-world application: Transpose yana da amfani a matrix calculations da Machine Learning, musamman lokacin da ake buƙatar sauya orientation na dataset.

Lesson 5 – resize()
What is resize()?

np.resize() is used to change the shape and size of an array.

Unlike reshape(), np.resize() can change the total number of elements.

Important difference: reshape() vs resize()
reshape()	            np.resize()
-> Changes shape	| Changes shape and can change size
-> Total elements must remain equal	| Can increase or decrease elements
-> Does not repeat elements | 	Repeats elements if new size is larger
-> Usually returns a view when possible	| Returns a new array

Lesson 6 – concatenate()
What is concatenate()?

np.concatenate() is used to join two or more arrays along an existing axis.

A Hausa: Yana haɗa arrays biyu ko fiye su zama array guda ɗaya.

Lesson 7 – vstack()
What is vstack()?

np.vstack() is used to stack arrays vertically, one above another.

Lesson 8 – hstack()
What is hstack()?

np.hstack() is used to stack arrays horizontally, side by side.

Difference between vstack()  |  and hstack()
vstack()	            hstack()
Vertical stacking       Horizontal stacking
Places arrays one above another  |	Places arrays side by side
1D inputs become rows	| 1D inputs are joined into one row
