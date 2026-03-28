# Movie Recommendation System

A machine learning project that builds a movie recommendation engine using 
collaborative filtering and cosine similarity. Built to demonstrate how 
real-world recommendation systems like Netflix and Amazon work under the hood.

## Overview

Using the MovieLens dataset of 100,836 ratings across 9,742 movies, this 
project builds a user-based collaborative filtering system that recommends 
movies based on rating patterns from similar users. Type in any movie title 
and get back the top 10 most similar movies with similarity scores.

## Tech Stack

- Python 3
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- Jupyter Notebook

## Key Concepts Covered

- Collaborative filtering
- Cosine similarity
- User-movie matrix construction
- Sparse matrix handling
- Data exploration and visualization

## Results

- Built a 610 x 9,724 user-movie rating matrix
- Calculated cosine similarity across all 9,724 movies
- Recommendation function accepts any movie title and returns top N similar movies
- Visualized similarity scores with clean horizontal bar charts

## Example Output

Recommendations for Toy Story (1995):
- Toy Story 2 (1999) — similarity: 0.573
- Jurassic Park (1993) — similarity: 0.566
- Independence Day (1996) — similarity: 0.564
- Star Wars: Episode IV - A New Hope (1977) — similarity: 0.557
- Forrest Gump (1994) — similarity: 0.547

## How to Run

1. Clone the repo
2. Download the MovieLens Latest Small dataset from 
grouplens.org/datasets/movielens/latest
3. Place `movies.csv` and `ratings.csv` in the project folder
4. Install dependencies: `pip install pandas numpy scikit-learn matplotlib seaborn`
5. Open `movie-recommendation-system.ipynb` in Jupyter
6. Run all cells top to bottom
7. Call `get_recommendations("Your Movie Title")` to get recommendations

## Dataset

MovieLens Latest Small dataset from GroupLens Research at the University 
of Minnesota. Contains 100,836 ratings from 610 users across 9,742 movies.
