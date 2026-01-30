# Exploratory Data Analysis of Netflix Movies & TV Shows

## Project Overview

This project performs an in-depth Exploratory Data Analysis (EDA) on Netflix’s movies and TV shows dataset to uncover patterns, trends, and insights related to content type, growth over time, country-wise production, genres, durations, and audience ratings.

The goal of this project is to demonstrate practical data analysis skills using Python and popular data science libraries while working with real-world, messy data.

---

## Dataset

* **Source:** Kaggle – *Netflix Movies and TV Shows Dataset*
* **Description:** Contains information about movies and TV shows available on Netflix, including title, type, director, cast, country, release year, date added, rating, duration, and genres.

The raw dataset is kept unchanged, and all cleaning and transformations are performed within the analysis notebook.

---

## Tools & Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Key Questions Explored

* How has Netflix’s content library grown over the years?
* What is the distribution of Movies vs TV Shows?
* Which genres are most common on Netflix?
* Which countries contribute the most content?
* How does Netflix’s content production compare between India and the United States?
* What audience ratings are most common on the platform?

---

## Data Cleaning & Feature Engineering

* Handled missing values in key columns
* Converted `date_added` to datetime format and extracted year
* Cleaned and normalized the `duration` column by separating:

  * Movie duration (minutes)
  * TV show duration (seasons)
* Split multi-valued columns such as genres and countries for accurate analysis

---

## Key Insights

* Netflix experienced rapid content growth after 2016, indicating aggressive platform expansion.
* Movies dominate the catalog, though TV shows show steady growth over time.
* Drama-related genres are the most prevalent across the platform.
* The United States is the largest content producer, followed by India as a major non-US contributor.
* Most content is targeted toward mature and teenage audiences, with TV-MA and TV-14 being the most common ratings.

---

## Visualizations

The project includes multiple visualizations such as:

* Movies vs TV Shows distribution
* Year-wise content growth trends
* Top genres and countries
* India vs United States content comparison
* Rating distribution by content type

---

## Project Structure

```
Netflix_EDA/
│
├── data/
│   └── netflix_titles.csv
│
├── notebooks/
│   └── netflix_eda.ipynb
│
├── images/
│   └── plots/
│
├── README.md
└── requirements.txt
```

---

## Conclusion

This project demonstrates a complete exploratory data analysis workflow—from raw data cleaning to insightful visual storytelling. It highlights the ability to work with real-world datasets, extract meaningful insights, and communicate findings effectively.

---

## Future Work

* Sentiment analysis on show descriptions
* Content trend comparison before and after COVID-19
* Integration with machine learning models for recommendation or clustering
