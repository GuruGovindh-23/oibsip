TASK-1: EDA on Retail Sales analysis 

Objective
The purpose of this analysis is to explore and visualize sales data from a menu dataset to identify top-selling products, category performance, monthly sales trends, and correlations between numeric features.

Steps Performed
1. Data Loading – Imported menu.csv using pandas.
2. Data Inspection – Viewed first 5 rows, checked column info, and identified missing values.
3. Data Cleaning – Removed missing values to ensure accurate analysis.
4. Exploratory Data Analysis (EDA) –
Descriptive statistics of numerical and categorical data.
Monthly sales trend visualization (if date data is available).
Top 10 selling products chart.
Sales by category chart.
Correlation heatmap for numerical variables.
5. Insights & Recommendations – Generated suggestions based on data trends.

Tools Used
Python – For data processing and visualization.
Pandas – For data manipulation.
Matplotlib & Seaborn – For creating charts and heatmaps.

Outcome
Identified top-selling products for targeted promotions.
Highlighted category sales performance to improve inventory strategy.
Analyzed monthly sales patterns to plan for high/low demand seasons.
Provided data-driven recommendations for business decision-making.


TASK-2: Customer Segmentation with K-Means

Objective
The goal of this project is to segment customers into distinct groups based on their purchasing behavior and demographics, enabling targeted marketing strategies and improved customer relationship management.

Dataset
File used: ifood_df.csv
Data columns before cleaning: Included demographic details, purchase history, campaign responses, and other metrics.
Targeted columns for clustering: Only numerical features (excluding IDs, dates, and campaign response flags).

Steps Performed
1. Data Loading & Initial Inspection
Loaded the dataset and printed its shape and first 5 rows for a quick overview.

2. Data Cleaning
Removed irrelevant columns:
ID, DtCustomer, Z_CostContact, Z_Revenue
Campaign acceptance columns (AcceptedCmp1 to AcceptedCmp5)
Kept only numerical (int64, float64) columns for clustering.
Dropped rows with missing values.

3. Feature Scaling
Standardized features using StandardScaler to ensure all features contribute equally to distance calculations.

4. Finding Optimal Number of Clusters
Used the Elbow Method to plot WCSS (Within-Cluster Sum of Squares) for k in range 1–10.

5. K-Means Clustering
Selected k = 4 clusters.
Fitted K-Means and assigned each customer to a cluster.

6. Dimensionality Reduction (PCA)
Reduced data to 2 dimensions for visualization using Principal Component Analysis.
Plotted clusters in 2D space for easy interpretation.

7. Cluster Summary
Calculated average values of features within each cluster.
Counted the number of customers in each cluster.

Tools & Libraries Used
Python (pandas, numpy)
Matplotlib & Seaborn (visualization)
Scikit-learn (StandardScaler, KMeans, PCA)

Outcome
Identified 4 distinct customer segments.
Provided cluster characteristics (average spending, purchasing habits, etc.).
Visualized customer groups in a 2D PCA projection for better understanding.


TASK-3: Sentiment Analysis using Naive Bayes

Objective
The goal of this project is to classify user reviews into positive, neutral, or negative sentiments using the Naive Bayes classifier. The model uses TF-IDF vectorization to convert text data into numerical form for processing.

Tools & Libraries Used
Python – Programming language
Pandas – Data handling and manipulation
NumPy – Numerical operations
Seaborn & Matplotlib – Data visualization
Scikit-learn – Machine learning model (Naive Bayes), vectorization, and evaluation metrics

Steps Performed
1. Data Creation
Created a small dataset containing reviews and corresponding sentiment labels (positive, neutral, negative).

2. Data Visualization
Used Seaborn countplot to visualize sentiment distribution in the dataset.

3. Data Preprocessing
Converted sentiment labels into numerical form:
negative → -1
neutral → 0
positive → 1
Applied TF-IDF Vectorization to transform text reviews into numerical vectors while removing English stop words.

4. Model Training
Split the dataset into training (70%) and testing (30%) sets.
Trained a Multinomial Naive Bayes classifier on the training data.

5. Model Evaluation
Calculated accuracy score of the model.
Generated a classification report showing precision, recall, and F1-score for each sentiment class.
Created a confusion matrix and visualized it with a heatmap.

Outcome
The model successfully classified user reviews into three sentiment categories.
Outputs included:
Accuracy score
Classification report
Confusion matrix visualization

Visualizations
1. Sentiment Distribution – Shows how many reviews fall into each sentiment category.
2. Confusion Matrix Heatmap – Displays the model’s prediction accuracy for each sentiment class.
