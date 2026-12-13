# Spotify Tracks Clustering

Clustering popular Spotify tracks by their audio features with K-Means.

## What is inside

- The Ultimate Spotify Tracks DB from Kaggle (232 725 tracks), downloaded with `kagglehub`.
- Filtering to tracks with popularity 85 and above (417 tracks) and standardization of 11 numeric features.
- Choosing the number of clusters with the elbow method (`k` from 2 to 15).
- K-Means with `k=5`.
- Interactive 3D view of the clusters in the space of the first three principal components (PCA).
- A heatmap of cluster centers in z-scores to describe what each cluster has in common, for example energetic dance tracks.

## Results

| Cluster | Tracks |
|---|---|
| 0 | 64 |
| 1 | 98 |
| 2 | 62 |
| 3 | 69 |
| 4 | 124 |

## Run

```
pip install -r requirements.txt
jupyter notebook clustering.ipynb
```

The dataset is downloaded automatically. A Kaggle account may be required.
