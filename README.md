Customer Segmentation with Clustering 🛍️
Project Objective: To use unsupervised machine learning to identify distinct groups of customers within a mall's dataset. By segmenting customers based on multiple dimensions (income, age, spending habits), we can provide rich, actionable insights to the marketing team for highly targeted campaigns.

Core Concepts We'll Cover:
Unsupervised Learning: Understanding the difference between supervised and unsupervised learning.
Clustering Fundamentals & K-Means: A deep dive into how the K-Means algorithm works.
The Elbow Method: A critical technique for finding the optimal number of clusters (k).
Multi-dimensional EDA: Exploring relationships between all features using 2D and 3D plots.
Multiple Segmentation Models: Building and interpreting different clustering models based on different feature sets.
Hierarchical Clustering: A brief introduction to an alternative clustering method.
Data-Driven Personas: Translating cluster statistics into actionable business strategies.
Theoretical Concept: What is Unsupervised Learning?
So far, we have worked with supervised learning, where our datasets had a specific target variable we were trying to predict (e.g., SalePrice, Survived). The model learns the relationship between features and the known target.

Unsupervised learning is different. Here, we work with datasets that do not have a target variable. The goal is not to predict a known outcome, but to discover hidden patterns, structures, and relationships within the data itself.

Clustering is the most common type of unsupervised learning. The objective is to group data points into clusters, such that points within the same cluster are very similar to each other, and points in different clusters are very dissimilar.
Performed an in-depth EDA: Used 2D and 3D plots to explore customer data from multiple angles.
Built two distinct segmentation models: Created an income-based model and an age-based model, showing that segmentation is not a one-size-fits-all process.
Used the Elbow Method to programmatically determine the optimal number of clusters for each scenario.
Introduced Hierarchical Clustering as an alternative method and used its dendrogram to validate our choice of k.
Created quantitative, data-driven personas for each segment, providing the marketing team with precise, actionable insights for targeted campaigns.
This project highlights how different clustering approaches can uncover different facets of customer behavior, providing a richer, more nuanced understanding than a single model alone.

Submission Criteria
Based on the project objectives and the insights gained from the initial analysis, here are the key criteria for your submission:

Explore Gender vs. Spending Score: Analyze the relationship between 'Gender' and 'Spending Score (1-100)' to see if gender plays a significant role in spending habits. Visualizations and summary statistics would be helpful here.
Apply Feature Engineering for Clustering: Create a new feature using existing data (Feature Engineering). Then, explore if clustering can be effectively performed using this newly engineered feature in combination with one or more existing features. Document the feature engineering process, the chosen features for clustering, the determination of the optimal number of clusters (e.g., using the Elbow Method), and the resulting cluster visualization and interpretation.
