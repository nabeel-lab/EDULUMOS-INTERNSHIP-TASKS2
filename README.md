🎯 Project Objective

The main objective of this project is to:

Analyze customer demographic and behavioral data

Identify meaningful customer groups

Segment customers based on Annual Income and Spending Score

Provide business-oriented insights using clustering

🛠 Tools & Technologies Used

Python

Pandas & NumPy (data manipulation)

Matplotlib & Seaborn (data visualization)

Scikit-learn (K-Means clustering)

Jupyter Notebook

Git & GitHub

📊 Data Analysis & Visualization
Gender Distribution

A count plot is used to analyze the gender composition of customers.

Observation:

Male and female customers are almost equally represented.

Insight:

The customer base does not show strong gender bias.

Age Distribution

A distribution plot is used to study customer age groups.

Observation:

Most customers fall between 20–40 years.

Insight:

The mall mainly attracts young and middle-aged adults, who are typically active spenders.

Annual Income Distribution

A histogram visualizes income spread among customers.

Observation:

Customers are distributed across low, medium, and high income groups.

Insight:

Income diversity makes customer segmentation necessary.

Spending Score Distribution

A histogram shows variation in customer spending behavior.

Observation:

Spending scores vary widely, independent of income.

Insight:

High income does not always imply high spending and vice versa.

🤖 K-Means Clustering
Why K-Means?

K-Means is an unsupervised machine learning algorithm used to:

Group customers with similar behavior

Identify hidden patterns in data

Perform market segmentation without labeled data

Features Used:

Annual Income

Spending Score

Choosing the Number of Clusters (Elbow Method)

An elbow curve (WCSS vs number of clusters) is plotted.

Observation:

The optimal number of clusters is K = 5.

📈 Cluster Visualization & Interpretation

A scatter plot is used to visualize customer clusters.

Cluster Interpretations:

Low Income – Low Spending
Low-value customers; suitable for basic offers.

High Income – Low Spending
Potential customers; require targeted marketing.

Low Income – High Spending
Loyal customers; respond well to promotions.

High Income – High Spending
Best customers; ideal for premium services and VIP benefits.

Medium Income – Medium Spending
Average customers; can be nurtured into higher segments.

🧠 Business Insights

Customer spending behavior varies significantly

Income alone does not define customer value

K-Means clustering provides actionable customer segmentation

Visualization makes patterns easier to interpret for decision-making

👤 Author

Nabeel
GitHub: nabeel-lab
