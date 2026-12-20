## NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
# NumPy Program - Find Indices Where x >= y
## import numpy as np

## x = np.array([3, 5, 2, 8, 6])
## y = np.array([2, 5, 4, 7, 9])

## print("Array x:", x)
## print("Array y:", y)
## print("x > y :", x > y)
## print("x == y:", x == y)

## indices = np.where((x > y) | (x == y))
## print("Indices where x >= y:", indices[0])
## Output
## Array x: [3 5 2 8 6]
## Array y: [2 5 4 7 9]
## x > y : [ True False False  True False]
## x == y: [False  True False False False]
## Indices where x >= y: [0 1 3]
<img width="690" height="247" alt="image" src="https://github.com/user-attachments/assets/5150ae3f-16c1-448e-89a2-c2a93bef4e86" />


## Result
Successfully wrote a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.
