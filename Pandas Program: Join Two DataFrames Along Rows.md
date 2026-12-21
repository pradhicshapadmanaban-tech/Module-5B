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

Add code here
```
import pandas as pd

# Create the first DataFrame
df1 = pd.DataFrame({
    'Name': ['Arun', 'Bala'],
    'Age': [20, 21]
})

# Create the second DataFrame
df2 = pd.DataFrame({
    'Name': ['Charan', 'David'],
    'Age': [19, 22]
})

print("First DataFrame:")
print(df1)

print("\nSecond DataFrame:")
print(df2)

# Join two DataFrames row-wise
df3 = pd.concat([df1, df2], axis=0, ignore_index=True)

print("\nNew DataFrame after concatenation:")
print(df3)
```
## Output
```
First DataFrame:
   Name  Age
0  Arun   20
1  Bala   21

Second DataFrame:
     Name  Age
0  Charan   19
1  David   22

New DataFrame after concatenation:
     Name  Age
0    Arun   20
1    Bala   21
2  Charan   19
3   David   22
```
## Result
Thus, the Python program to join two DataFrames along rows using Pandas and store the combined data in a new DataFrame was executed successfully.
