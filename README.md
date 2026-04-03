# Customer Segmentation using K-Means Clustering

##  Objective

The goal of this project is to segment customers into different groups based on their income and spending behavior. This helps businesses understand customer patterns and make better marketing decisions.

##  Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

##  Approach

1. Loaded and cleaned the dataset to handle missing values and duplicates
2. Selected relevant numerical features for analysis
3. Scaled the data using StandardScaler
4. Used the Elbow Method to find the optimal number of clusters
5. Applied K-Means clustering to segment customers
6. Visualized clusters and centroids
7. Applied PCA for better visualization
8. Labeled clusters into meaningful customer groups

##  Key Insights

* Customers with high income and high spending are the most valuable segment
* Some customers have high income but low spending, indicating potential for targeted marketing
* Low income and low spending customers contribute the least to revenue
* Customer behavior varies significantly across different segments

##  Conclusion

K-Means clustering successfully divided customers into meaningful groups based on their behavior. These insights can help businesses target the right customers, improve marketing strategies, and increase overall profitability.

##  Output

* Segmented customer dataset saved as CSV
* Visualizations of customer clusters
* PCA-based cluster representation

##  Future Improvements

* Use more features like age or purchase history
* Try other clustering algorithms like DBSCAN or Hierarchical Clustering
* Build a recommendation system based on customer segments
