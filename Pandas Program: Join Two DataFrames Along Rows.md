# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
# Pandas Program - Join Two DataFrames Along Rows
## import pandas as pd

## student_data1 = pd.DataFrame({
##    "student_id": ["S1", "S2", "S3"],
##    "name": ["Arun", "Kiran", "Meera"],
##    "marks": [88, 76, 92],
## })

## student_data2 = pd.DataFrame({
##    "student_id": ["S4", "S5", "S6"],
##    "name": ["Priya", "Vikram", "Divya"],
##    "marks": [84, 91, 79],
## })

##  combined_data = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)

## print("Student DataFrame 1:")
## print(student_data1)
## print("\nStudent DataFrame 2:")
## print(student_data2)
## print("\nCombined DataFrame (joined along rows):")
## print(combined_data)

## Output
## Student DataFrame 1:
##  student_id   name  marks
## 0         S1   Arun     88
## 1         S2  Kiran     76
## 2         S3  Meera     92

## Student DataFrame 2:
##  student_id    name  marks
## 0         S4   Priya     84
## 1         S5  Vikram     91
## 2         S6   Divya     79

## Combined DataFrame (joined along rows):
##  student_id    name  marks
## 0         S1    Arun     88
## 1         S2   Kiran     76
## 2         S3   Meera     92
## 3         S4   Priya     84
## 4         S5  Vikram     91
## 5         S6   Divya     79
<img width="695" height="627" alt="image" src="https://github.com/user-attachments/assets/bbc7f41b-5310-4048-b48a-aa621c9cb132" />





## Result
 Thus, the Pandas program to join two DataFrames along rows using pd.concat(..., axis=0) was executed successfully.

