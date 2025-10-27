# Nav.demo
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv")

print("----- Head (top 5 rows) -----")
print(df.info())

print("\n----- Info -----")
print(df.info())

print("\n----- Describe-----")
print(df.describe())

print("\n----- Missing Values-----")
print(df.isnull().sum())
