# Star Clustering Analysis

This project performs an unsupervised clustering analysis on a dataset of stars based on their physical features. The goal is to discover natural groupings of stars without prior labels and gain insights into stellar classifications through clustering methods and dimensionality reduction.

## Dataset
- The dataset contains 240 observations of stars.
- Each star is described by 7 features:
  - Temperature (K)
  - Luminosity (L/Lo)
  - Radius (R/Ro)
  - Absolute Magnitude (Mv)
  - Star type (categorical)
  - Star color (categorical)
  - Spectral Class (categorical)

## Methodology

- Numerical features were scaled using StandardScaler.
- Principal Component Analysis (PCA) was applied to reduce dimensionality, with 3 components chosen based on explained variance.
- Three clustering algorithms were trained and compared:
  - KMeans (optimal clusters k=6, selected using Elbow Method)
  - DBSCAN (eps=0.5, min_samples=6)
  - Mean Shift (bandwidth estimated with quantile=0.3)

## Results

- KMeans achieved the highest Silhouette Score (0.557) after PCA.
- DBSCAN and Mean Shift produced moderate Silhouette Scores (0.506 and 0.522, respectively).
- Adjusted Rand Index (ARI) was computed to compare clustering results with star type labels.
- Visualization and interpretation of clusters were performed to relate to astrophysical star categories.

## Insights

- Clusters formed by KMeans align well with known star types.
- PCA was effective in preserving variance and improving clustering.
- DBSCAN helped identify potential outliers or rare stars.
- Mean Shift provides flexible cluster detection but less alignment with known types.

## Limitations & Future Work

- Dataset size is moderate; larger datasets may improve results.
- Categorical features were not fully leveraged; encoding could enhance analysis.
- Future work could explore supervised learning within clusters or hybrid clustering approaches.
- Additional astrophysical features such as metallicity and age could provide deeper insights.

## Star Type Explanation

- **0 – Brown Dwarf**: Small, cool stars that do not sustain hydrogen fusion.
- **1 – Red Dwarf**: Small, cool, low-mass stars with long lifespans.
- **2 – White Dwarf**: Dense, hot remnant cores of dead stars.
- **3 – Main Sequence Star**: Stars fusing hydrogen into helium, like our Sun.
- **4 – Subgiant**: Transition phase between main sequence and giant stars.
- **5 – Supergiant**: Very large, luminous stars in late evolutionary stages.

---

*Project created by Mohammed alrobae*  
*Date: August 3, 2025*
