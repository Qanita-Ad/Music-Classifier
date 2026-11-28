# Guess the Genre: Music Classifier

A machine learning project that guesses the genre of a song (pop, rock, hip-hop, classical, edm or jazz)
from its Spotify audio features.

## Files
- genre_classifier.ipynb - the full notebook (cleaning, EDA, models, clustering, demo)
- songs_clean.csv - the cleaned data: 2826 songs, 471 per genre
- README.md - this file
- The raw data (dataset.csv) is the Spotify Tracks Dataset on Kaggle:
  https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

## How to run
1. Put dataset.csv in the same folder as the notebook.
2. Install the libraries: pip install pandas numpy matplotlib seaborn scikit-learn
3. Run all the cells from top to bottom (Kernel > Restart and Run All).

## Features used
danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, valence, tempo

## Results on the test set (566 songs)
| Model | Test accuracy | Test macro F1 |
|---|---|---|
| Baseline | 16.6% | 0.047 |
| KNN | 54.4% | 0.545 |
| Decision Tree | 47.2% | 0.469 |
| Random Forest | 58.5% | 0.584 |

The final model is the Random Forest. Classical is the easiest genre to guess and pop is the hardest.
K-Means without labels finds a clear classical group, but the other genres overlap (Adjusted Rand Index
0.15).

## Team
| Member | Work |
|---|---|
| Abdul Rehman | Project setup, data audit, choosing the 6 genres, cleaning, data dictionary, sources |
| Abdullah Rasool | Descriptive statistics, EDA charts and interpretation, class shared files, report |
| Salmana Adnan | Train/test split, baseline, KNN with tuning, Decision Tree, Random Forest, test metrics, error analysis |
| Qanita Adnan | K-Means clustering, predict_genre() demo, final notebook, README, ZIP |

