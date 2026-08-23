# 📚 Student Performance Analysis (EDA Project)

Hi! Welcome to my Data Analysis project. In this project, I wanted to understand **what actually affects a student's marks in exams**. Is it studying for long hours, getting enough sleep, or having extra tutoring? Let's find out using Python!

---

## 🎯 What is the Goal of this Project?
Many times we wonder: *"If I sleep 8 hours, will I get better marks?"* or *"Does studying 2 extra hours really make a big difference?"* 

To answer these questions, I created a dataset of 100 students containing:
* **Study Hours:** How many hours they study per day.
* **Attendance:** Their school attendance percentage.
* **Sleep Hours:** How much sleep they get daily.
* **Parent Education:** High School, Bachelor's, or Master's degree.
* **Exam Score:** Final exam marks (out of 100).

---

## 🔍 How I Analyzed the Data (Step-by-Step)

### 1. Data Setup & Health Check
* Loaded the data using **Pandas** and checked if there were any missing or broken values.
* Used `df.describe()` to check the average (mean), minimum, and maximum scores of students.

### 2. Data Visualizations (Creating Charts)
To make the numbers easy to understand, I made 4 types of charts using **Seaborn** & **Matplotlib**:
* **Histogram:** Showed how student scores were distributed (most students scored between 60 to 80).
* **Scatter Plot:** Compared `Study Hours` directly with `Exam Score`.
* **Box Plot:** Compared marks based on `Parent Education Level`.
* **Correlation Heatmap:** Calculated mathematical relationships between all factors.

---

## 💡 What Did the Data Tell Us? (Main Takeaways)

1. **Study Hours matter the MOST (Score: 0.84 out of 1.0):** 
   - There is a very strong positive connection between study hours and exam scores. Students studying 7+ hours almost always scored above 85 marks.

2. **Sleep Duration had very little direct impact (Score: 0.07):** 
   - Sleeping more or less didn't directly change the test score. Sleep is good for health, but study consistency is what brings marks!

3. **Parent Education trend:** 
   - Students whose parents held higher degrees showed a slight positive increase in average performance.

---

## 🛠️ Tools & Libraries Used
* **Python:** Programming Language
* **Pandas & NumPy:** For managing and organizing data tables
* **Seaborn & Matplotlib:** For drawing clean and colorful charts
* **JupyterLab:** Notebook environment used for writing code

---

### 👤 Created by:
**Pawani Sharma**  
*4rth Year Computer Engineering Student*
