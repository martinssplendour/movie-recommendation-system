# Movie Recommendation System

A content-based movie recommender that suggests similar films using text features and cosine similarity.

## Overview

This project builds a simple recommendation engine from movie metadata. It combines descriptions, genres, actors, and ratings into a single text representation, converts the text with TF-IDF, and ranks similar movies using cosine similarity.

## What It Demonstrates

- Data preparation with pandas
- Feature engineering from text metadata
- TF-IDF vectorization
- Cosine similarity ranking
- Content-based recommendation logic

## Project Structure

```text
notebooks/
  movie_recommendation_system.ipynb
data/
  README.md
requirements.txt
README.md
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

## Run

```bash
jupyter notebook notebooks/movie_recommendation_system.ipynb
```

## Next Improvements

- Load a larger external movie dataset.
- Add user ratings and collaborative filtering.
- Package the recommender as a small Streamlit app.
- Add tests for recommendation output.
