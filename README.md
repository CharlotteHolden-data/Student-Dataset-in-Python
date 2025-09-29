# Student Dataset Analysis 📚👩‍🎓👨‍🎓

[Link to My notebook](https://colab.research.google.com/drive/1ByF2uZiXquHxGK6ej5dtf59BaomygT12)

This repository contains an analysis of a student dataset imported from an Excel file using **Pandas**. The dataset includes information on students' marks, gender, and class.

## Key Operations

1. **Data Import** 📥
   - Imported the student data from an Excel file using `pd.read_excel()`.

2. **Complex Queries** 🔍
   - **Average Marks Calculation**: 
     - Calculated the average marks for all students, male students, and female students.
     ```python
     average_mark_all = df['mark'].mean()
     average_mark_male = df[df['gender'] == 'male']['mark'].mean()
     average_mark_female = df[df['gender'] == 'female']['mark'].mean()
     ```

   - **Maximum and Minimum Marks**: 
     - Identified the maximum and minimum marks overall and by gender.
     ```python
     max_mark = df['mark'].max()
     min_mark = df['mark'].min()
     max_mark_male = df[df['gender'] == 'male']['mark'].max()
     max_mark_female = df[df['gender'] == 'female']['mark'].max()
     ```

   - **Conditional Filtering**: 
     - Filtered students based on class and marks, including finding female students who scored above their class average.
     ```python
     df[(df['gender'] == 'female') & (df['mark'] > df['class_average'])]
     ```

## Conclusion

This analysis demonstrates the use of Pandas for data manipulation and querying, providing insights into student performance based on gender and class. 🚀
