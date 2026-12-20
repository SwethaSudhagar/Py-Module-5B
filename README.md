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
