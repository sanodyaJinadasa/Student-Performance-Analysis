# Student Performance Analysis & Prediction

This repository contains a complete analysis and predictive modeling workflow for a **Student Performance Dataset**. The project explores the relationship between study habits, attendance, and student scores, and compares different regression models to predict total scores.

---

## Dataset

The dataset is sourced from Kaggle: [Student Performance Dataset](https://www.kaggle.com/datasets/nabeelqureshitiii/studentperformance-dataset).  
Download the dataset locally and place it in the `data/` folder (or adjust the path in the code accordingly).

---

## Project Setup

**Required Libraries:**

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression, Ridge, Lasso
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import r2_score
