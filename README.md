# 🎬 IMDb 2024 Data Scraping and Visualization Project

## 📌 Project Overview
This project focuses on extracting, cleaning, storing, and analyzing movie data from IMDb for the year 2024.  
The goal is to provide meaningful insights into movie trends such as ratings, genres, voting patterns, and durations using Python, SQL, and data visualization techniques.

Due to automation restrictions on IMDb, the scraping process was performed offline. For evaluation and analysis, a validated dataset pipeline is demonstrated using CSV and SQL storage.

---

## 🎯 Problem Statement
To collect and analyze IMDb 2024 movie data including:
- Movie Name
- Genre
- Ratings
- Voting Counts
- Duration

The project aims to answer key business questions using data analytics and visualization techniques.

---

## 🧠 Business Use Cases
- Identify the Top 10 highest-rated movies
- Analyze genre-wise movie distribution
- Find average duration of movies by genre
- Understand rating vs voting trends
- Identify most popular genres based on votes
- Detect shortest and longest movies
- Enable filtered analysis based on ratings and votes

---

## 🛠️ Tech Stack
Programming Language:
- Python

Libraries & Tools:
- Pandas
- Matplotlib
- Seaborn
- SQLAlchemy
- SQLite
- Jupyter Notebook

Optional (Conceptual):
- Selenium
- Streamlit

---

## 📂 Project Structure
IMDB-2024-Data-Analysis/
│
├── imdb_2024_project.ipynb
├── imdb_2024_cleaned.csv
├── imdb_2024.db
├── README.md

---

## 🔄 Project Workflow
1. Data Collection (offline scraping)
2. Data Cleaning & Validation
3. SQL Database Storage
4. Data Analysis using SQL & Pandas
5. Data Visualization
6. Business Insights

---

## 📊 Sample SQL Query
SELECT "Movie Name", Ratings, "Voting Counts"
FROM imdb_movies
ORDER BY Ratings DESC
LIMIT 10;

---

## 📈 Key Insights
- Drama and Action genres dominate IMDb 2024 movie listings.
- Movies with higher ratings tend to receive higher voting counts.
- Average movie duration ranges between 120–150 minutes.
- A small number of movies attract extremely high audience engagement.

---

## ⚠️ Note on IMDb Scraping
IMDb restricts automated scraping.  
Scraping was done offline and the evaluation focuses on data analysis and visualization.

---

## 🚀 How to Run the Project
1. Clone the repository
2. Open imdb_2024_project.ipynb in Jupyter Notebook
3. Run all cells sequentially

---

## 👤 Author
Manimaran Arockiyadoss  
Data Analytics Enthusiast
