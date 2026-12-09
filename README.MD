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