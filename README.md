# Netflix Movie & TV Show Recommendation System

A content-based recommendation system built with Python that suggests 
Netflix movies and TV shows based on genre and description similarity.

## Overview
Given a title you've watched, the system recommends 5 similar titles 
by combining genre clustering and description analysis.

## How It Works
1. **K-Means Clustering** — Groups titles into 10 genre-based clusters
2. **TF-IDF Vectorization** — Extracts keywords from show descriptions 
   to represent content
3. **K-Nearest Neighbors (KNN)** — Finds the most similar titles using 
   cosine similarity on TF-IDF vectors
4. **Jaccard Similarity** — Measures genre overlap between titles for 
   better filtering

## Dataset
[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) 
from Kaggle

## Built With
- Python
- pandas, scikit-learn
- Jupyter Notebook

## How to Run
1. Clone the repo
2. Open `IE0005 MiniProject.ipynb` in Jupyter Notebook
3. Run all cells
4. Enter a Netflix title when prompted to get 5 recommendations

## Example
Input: `Squid Game`  
Output: Kakegurui, Containment, Sparta, The Spy, Til Death Do Us Part
