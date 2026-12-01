# A4-Python-4.3
Python Lab 4 – Question 3

Handling Missing Values Using Pandas

Aim

To create a Pandas DataFrame, handle missing values, calculate category-wise averages, and save the cleaned data into a CSV file.

Concepts Used

- Pandas: Python library used for data manipulation and analysis.
- DataFrame: A two-dimensional tabular data structure.
- "pd.to_numeric()": Converts values into numeric format.
- "isna().sum()": Counts missing values.
- "groupby()": Groups data based on categories.
- "transform()": Applies a function to each group.
- "fillna()": Replaces missing values.
- "mean()": Calculates the average.
- "sort_index()": Sorts categories alphabetically.
- "to_csv()": Saves the cleaned DataFrame into a CSV file.

Working

1. Import the Pandas library.
2. Take the number of records as input.
3. Accept category and value from the user.
4. Create a DataFrame using the records.
5. Convert values into numeric format.
6. Count the missing values.
7. Fill missing values using category-wise mean.
8. Calculate category-wise averages.
9. Display averages in alphabetical order.
10. Save the cleaned data as "cleaned_data.csv".

Sample Input

6
Math 80
Science NA
Math NA
Science 90
English 70
English NA

Output

Missing Values Filled: 3

English: 70.00
Math: 80.00
Science: 90.00

Conclusion

Successfully created a Pandas DataFrame, identified and handled missing values using category-wise mean, calculated category-wise averages, and saved the cleaned dataset into a CSV file.

Tools Used

- Python
- Google Colab
- Pandas Library
