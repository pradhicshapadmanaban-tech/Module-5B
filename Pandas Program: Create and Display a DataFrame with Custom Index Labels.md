# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
Add code here
```
import pandas as pd

# Create a dictionary
data = {
    'Name': ['Arun', 'Bala', 'Charan', 'David'],
    'Age': [20, 21, 19, 22],
    'Mark': [85, 90, 78, 95]
}

# Create a DataFrame with specific index labels
df = pd.DataFrame(data, index=['A', 'B', 'C', 'D'])

# Display the DataFrame
print("DataFrame:")
print(df)
```
## Output
```
DataFrame:
     Name  Age  Mark
A    Arun   20    85
B    Bala   21    90
C  Charan   19    78
D   David   22    95
```
## Result
Thus, the Python program to create and display a DataFrame using the Pandas library with specific index labels was executed successfully.
