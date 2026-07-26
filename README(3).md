# Large-Scale Geographic Consumer Clustering & High-Dimensional Visualizations

## Student

**Name:** Ramya J

## Objective

This project applies **K-Means Clustering** to a house sales dataset to
group properties based on geographic and housing characteristics. The
clustered data is visualized using geographic plots and PCA.

## Dataset

-   **File:** `kc_house_data.csv`
-   **Records:** 21,613
-   **Features Used:**
    -   price
    -   bedrooms
    -   bathrooms
    -   sqft_living
    -   floors
    -   lat
    -   long

## Tools & Libraries

-   Python
-   Google Colab
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn

## Machine Learning Technique

**Algorithm:** K-Means Clustering (Unsupervised Learning)

## Workflow

1.  Import libraries
2.  Load dataset
3.  Explore and clean data
4.  Select features
5.  Standardize features
6.  Find optimal clusters using the Elbow Method
7.  Train K-Means model
8.  Evaluate using Silhouette Score
9.  Visualize clusters on a geographic scatter plot
10. Reduce dimensions with PCA for visualization
11. Save clustered dataset

## Output

-   Elbow Method graph
-   Geographic cluster visualization
-   PCA visualization
-   Silhouette Score
-   Clustered dataset (`Clustered_House_Data.csv`)

## Conclusion

The project successfully groups similar houses into clusters using
K-Means. Geographic visualization and PCA help interpret the clustering
results, making it useful for consumer segmentation and location-based
analysis.
