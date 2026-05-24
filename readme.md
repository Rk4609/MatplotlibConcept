# Matplotlib Master Guide

## Introduction

Matplotlib is a powerful Python library used for data visualization and plotting graphs.

It helps developers and data analysts create:
- Line charts
- Bar charts
- Pie charts
- Histograms
- Scatter plots
- Statistical visualizations

Matplotlib is widely used in:
- Data Science
- Machine Learning
- AI
- Analytics
- Research

---

# Why Use Matplotlib?

- Easy graph creation
- Professional visualizations
- Works with NumPy & Pandas
- Industry standard plotting library
- Useful for data analysis

---

# Installation

```bash
pip install matplotlib
```

---

# Import Matplotlib

```python
import matplotlib.pyplot as plt
```

---

# Basic Line Plot

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y = [10, 20, 30, 40]

plt.plot(x, y)

plt.show()
```

---

# Understanding the Code

| Code | Meaning |
|------|----------|
| plt.plot() | Create graph |
| plt.show() | Display graph |

---

# Types of Graphs

## 1. Line Plot

Used for trends and continuous data.

```python
x = [1,2,3]
y = [10,20,30]

plt.plot(x,y)
plt.show()
```

---

## 2. Bar Chart

Used for comparison.

```python
names = ["A", "B", "C"]
marks = [80, 70, 90]

plt.bar(names, marks)

plt.show()
```

---

## 3. Pie Chart

Used for percentage distribution.

```python
data = [40, 30, 20, 10]

plt.pie(data)

plt.show()
```

---

## 4. Scatter Plot

Used for relationship between variables.

```python
x = [1,2,3,4]
y = [5,6,7,8]

plt.scatter(x,y)

plt.show()
```

---

## 5. Histogram

Used for frequency distribution.

```python
data = [1,2,2,3,3,3,4]

plt.hist(data)

plt.show()
```

---

# Labels and Title

```python
x = [1,2,3]
y = [10,20,30]

plt.plot(x,y)

plt.xlabel("X Axis")
plt.ylabel("Y Axis")
plt.title("My Graph")

plt.show()
```

---

# Change Line Color

```python
plt.plot(x, y, color="red")
```

---

# Change Line Style

```python
plt.plot(x, y, linestyle="dashed")
```

---

# Add Marker

```python
plt.plot(x, y, marker="o")
```

---

# Grid

```python
plt.grid()
```

---

# Figure Size

```python
plt.figure(figsize=(6,4))
```

---

# Multiple Plots

```python
x = [1,2,3]

y1 = [10,20,30]
y2 = [5,15,25]

plt.plot(x, y1)
plt.plot(x, y2)

plt.show()
```

---

# Save Graph

```python
plt.savefig("graph.png")
```

---

# Matplotlib with NumPy

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.array([1,2,3,4])
y = np.array([10,20,30,40])

plt.plot(x,y)

plt.show()
```

---

# Matplotlib with Pandas

```python
import pandas as pd
import matplotlib.pyplot as plt

data = {
    "Year":[2020,2021,2022],
    "Sales":[100,200,300]
}

df = pd.DataFrame(data)

plt.plot(df["Year"], df["Sales"])

plt.show()
```

---

# Real Industry Use Cases

- Sales analysis
- Stock market graphs
- Machine learning visualization
- AI model accuracy graphs
- Business dashboards
- Data reporting

---

# Advantages

- Easy to learn
- Flexible
- Powerful customization
- Large community support
- Industry standard

---

# Disadvantages

- Complex for very advanced visuals
- Styling can become lengthy

---

# Important Interview Questions

## What is Matplotlib?

Matplotlib is a Python library used for data visualization and plotting graphs.

---

## What is pyplot?

`pyplot` is a module in Matplotlib used for plotting graphs.

---

## Difference between plot and scatter?

| plot() | scatter() |
|--------|------------|
| Connected line graph | Separate points |

---

## Why use plt.show()?

To display the graph.

---

# Common Functions

| Function | Purpose |
|----------|----------|
| plt.plot() | Line graph |
| plt.bar() | Bar chart |
| plt.pie() | Pie chart |
| plt.scatter() | Scatter plot |
| plt.hist() | Histogram |
| plt.xlabel() | X-axis label |
| plt.ylabel() | Y-axis label |
| plt.title() | Graph title |
| plt.grid() | Add grid |
| plt.show() | Display graph |

---

# Mini Project Example

## Student Marks Visualization

```python
import matplotlib.pyplot as plt

students = ["Ravi", "Aman", "Rakesh"]
marks = [75, 88, 95]

plt.bar(students, marks)

plt.title("Student Marks")

plt.xlabel("Students")
plt.ylabel("Marks")

plt.show()
```

---

# Summary

Matplotlib is one of the most important Python libraries for data visualization. It is widely used in Data Science, AI, Machine Learning, Analytics, and Business Intelligence projects.
