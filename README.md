# 🎬 Content-Based Movie Recommendation System

## Overview

This project is a Content-Based Movie Recommendation System built using Python and Machine Learning. It recommends similar movies by analyzing movie metadata such as genres, cast, director, keywords, and plot overview. The system uses Natural Language Processing (NLP) and Cosine Similarity to find movies with similar content.

## Features

* Content-based movie recommendations
* Data cleaning and preprocessing
* Merged multiple movie datasets
* Feature extraction from genres, cast, crew, keywords, and overview
* NLP preprocessing using Porter Stemmer
* Text vectorization with CountVectorizer
* Similarity calculation using Cosine Similarity
* Interactive movie search through the console

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK

## Dataset

The project uses **The Movies Dataset** from Kaggle:

* movies_metadata.csv
* credits.csv
* keywords.csv

## Workflow

1. Load and merge movie datasets.
2. Clean missing and invalid data.
3. Extract genres, cast, director, keywords, and overview.
4. Create a combined text feature (`tag`).
5. Apply text preprocessing and Porter Stemming.
6. Convert text into vectors using CountVectorizer.
7. Compute Cosine Similarity.
8. Recommend the top similar movies based on user input.

## Installation

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system
pip install pandas numpy scikit-learn nltk
```

## Usage

```bash
python movie_2.py
```

Example:

```text
Enter movie: toy story

Recommended Movies:
- Toy Story 2
- A Bug's Life
- Monsters, Inc.
- Finding Nemo
- Cars
```

Type `quit` to exit the program.

## Project Structure

```text
movie-recommendation-system/
│── movie_2.py
│── movies_metadata.csv
│── credits.csv
│── keywords.csv
│── README.md
```

## Future Improvements

* Streamlit web application
* Movie poster integration using TMDB API
* Search suggestions and autocomplete
* Hybrid recommendation system
* Collaborative filtering support

## Author

**Aaradhya Gavali**
