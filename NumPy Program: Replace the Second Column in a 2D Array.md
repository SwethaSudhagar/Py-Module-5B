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
