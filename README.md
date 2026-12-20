# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
# NumPy Program - Column-wise Sorting of a 2D Array
## import numpy as np

## rows = int(input("Enter number of rows: "))
## cols = int(input("Enter number of columns: "))

## print("Enter the 2D array elements row by row (space-separated):")
## data = []
## for i in range(rows):
##    row = list(map(int, input(f"Row {i + 1}: ").split()))
##    data.append(row)

## arr = np.array(data)
## sorted_arr = np.sort(arr, axis=0)

## print("\nOriginal Array:")
## print(arr)
## print("\nColumn-wise Sorted Array:")
## print(sorted_arr)
## Output
## Enter number of rows: 3
## Enter number of columns: 3
## Enter the 2D array elements row by row (space-separated):
## Row 1: 9 2 7
## Row 2: 4 8 1
## Row 3: 3 5 6

## Original Array:
## [[9 2 7]
## [4 8 1]
## [3 5 6]]

## Column-wise Sorted Array:
## [[3 2 1]
## [4 5 6]
## [9 8 7]]
<img width="692" height="528" alt="image" src="https://github.com/user-attachments/assets/dc1fb996-8e5b-4ded-a43f-9ab6b5d85724" />


## Result:
Thus, the NumPy program to sort each column of a 2D array in ascending order using np.sort(..., axis=0) was executed successfully.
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
# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
# NumPy Program - Replace the Second Column in a 2D Array
## import numpy as np

## rows = int(input("Enter number of rows: "))
## cols = int(input("Enter number of columns (at least 2): "))

## print("Enter the 2D array elements row by row (space-separated):")
## data = []
## for i in range(rows):
##    row = list(map(int, input(f"Row {i + 1}: ").split()))
##    data.append(row)

## arr = np.array(data)
## new_col = np.array(list(map(int, input(f"Enter {rows} elements for the new second column (space-separated): ").split())))

## deleted = np.delete(arr, 1, axis=1)
## updated = np.insert(deleted, 1, new_col, axis=1)

## print("\nOriginal Array:")
## print(arr)
## print("\nUpdated Array (second column replaced):")
## print(updated)
## Output
## Enter number of rows: 3
## Enter number of columns (at least 2): 3
## Enter the 2D array elements row by row (space-separated):
## Row 1: 1 2 3
## Row 2: 4 5 6
## Row 3: 7 8 9
## Enter 3 elements for the new second column (space-separated): 10 20 30

## Original Array:
## [[1 2 3]
## [4 5 6]
## [7 8 9]]

## Updated Array (second column replaced):
## [[ 1 10  3]
## [ 4 20  6]
## [ 7 30  9]]
## <img width="696" height="561" alt="image" src="https://github.com/user-attachments/assets/91c3bde0-7f2a-4641-8b05-db5f0e29f0fd" />

## Result
Thus, the NumPy program to delete the second column from a 2D array and insert a new column at the same position was executed successfully.

## Result
Successfully wrote a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.
