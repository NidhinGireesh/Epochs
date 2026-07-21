# Day 01 of Epochs

##  Dataset

**Netflix Movies & TV Shows**

This dataset contains information about movies and TV shows available on Netflix.



##  Business Problem

Netflix receives a large number of new content submissions from different production houses. Manually categorizing each title as a Movie or TV Show can be time-consuming and error-prone. Netflix wants to automate this process by using metadata such as release year, duration, rating, country, and genres to classify new content accurately.



##  Machine Learning Problem

**Type:** Classification

### Justification

The target variable (`type`) consists of two categories:

- Movie
- TV Show

Since the goal is to predict one of these categories, this is a **Classification** problem.


##  Target Variable

- `type`


## 🔑 Key Features

- title
- director
- cast
- country
- release_year
- rating
- duration
- listed_in


##  Dataset Exploration

The dataset was explored using **Pandas** to examine:

- Dataset shape
- Column names
- Data types
- Missing values
- Summary statistics


##  Key Observations

1. Movies are significantly more numerous than TV Shows in the dataset.
2. Several columns such as `director`, `cast`, and `country` contain missing values.
3. The dataset contains content from multiple countries across a wide range of release years and content ratings.


##  Tools Used

- Python
- Google Colab
- Pandas


##  Files

- analysis.ipynb
- README.md
