# What Actually Makes a Song Famous?
### A Spotify Data Analysis

## About
Analysis of 114,000 Spotify tracks to find what makes a song popular.

## Questions Explored

1. Which genres have the highest average popularity?
2. Does song duration relate to popularity?
3. Is there a relationship between energy and popularity?
4. Is there a relationship between danceability and popularity?
5. How does classical music compare with other popular genres?
6. Which artist entries have the highest average track popularity?
7. Do explicit tracks have higher average popularity than non-explicit tracks?

## Key Findings

- Pop-film and K-pop had the highest average popularity among the genres analyzed.
- Songs in the 3.5–4 minute range had the highest average popularity among the duration groups analyzed.
- Energy showed virtually no linear relationship with popularity (correlation ≈ -0.002).
- Danceability also showed a very weak linear relationship with popularity (correlation ≈ 0.034).
- Classical music had considerably lower average popularity than genres such as pop-film and K-pop.
- Bad Bunny had the highest average track popularity among artist entries with at least 5 tracks in the      dataset.
- Explicit tracks had slightly higher average popularity than non-explicit tracks in this dataset.

## Limitations

- Popularity can be influenced by factors beyond audio features, such as marketing, artist recognition, playlists, social media and cultural trends.
- Correlation does not imply causation.
- The dataset is a snapshot of Spotify tracks and does not measure popularity trends over time.
- Artist collaborations are treated as single entries in the dataset.
- This project focuses on exploratory analysis rather than building a predictive model.
- 
## Tools Used
- Python,Pandas,NumPy,Matplotlib,Seaborn,Jupyter Notebook,Git & GitHub
- 
## Project Notebook
[View the full analysis](./analysis.ipynb)

## Dataset
**Source:** [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) from Kaggle

Contains 114,000 Spotify tracks with 21 audio features including energy, danceability, tempo, acousticness, popularity and more.

> Note: Dataset not included in this repo. Download from the link above and rename to `dataset.csv`
