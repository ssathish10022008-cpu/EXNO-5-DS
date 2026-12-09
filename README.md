# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding 
```python
# Step 1: Include the necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset
df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing data
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Categorical Feature Visualization
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, hue='sex', palette='pastel', legend=False)
plt.title("Passenger Count by Gender")
plt.show()

# Countplot - Survival vs Class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='class', data=df, palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title="Class")
plt.show()

# Step 5: Histogram - Continuous Data Distribution
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 6: Boxplot - Outlier Detection and Comparison
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, hue='pclass', palette='muted', legend=False)
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 7: Pairplot - Multiple Feature Interactions
sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 8: Correlation Heatmap - Numeric Feature Correlation
plt.figure(figsize=(10, 7))

# Select only numerical columns
corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()
```
# Output:
<img width="650" height="622" alt="scr1" src="https://github.com/user-attachments/assets/cb94aba6-17f7-4dea-9555-f5647b6be18e" />

<img width="801" height="486" alt="scr2" src="https://github.com/user-attachments/assets/d29976aa-d636-4d09-a1d0-0c2c94d6f544" />

<img width="585" height="636" alt="scr3" src="https://github.com/user-attachments/assets/28ee7862-5d6d-4dfa-96ed-b6b2475ef6a9" />

<img width="701" height="434" alt="scr4" src="https://github.com/user-attachments/assets/ee81b512-3d8a-488c-ad79-056048f11f2f" />

<img width="951" height="686" alt="scr5" src="https://github.com/user-attachments/assets/7e6b170a-2c7d-4917-ab56-aeddb48c903e" />

<img width="749" height="563" alt="scr6" src="https://github.com/user-attachments/assets/eab756b7-60e2-480c-95e8-0aad16640d11" />







# Result:
Thus the code and output verified successfully.
