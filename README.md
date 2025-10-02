## Credit Card Customer Segmentation using Clustering Techniques

This project applies a variety of unsupervised clustering techniques to segment credit card customers based on their credit and behavioral features. The goal is to uncover distinct customer profiles that can be used to drive targeted marketing, improve customer service strategies, and enhance overall business decision-making.

---

### Project Overview

The notebook presents a complete end-to-end customer segmentation workflow, including:

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering and standardization
* Dimensionality reduction (PCA and t-SNE) for visualization
* Clustering using multiple methods:

  * **KMeans Clustering**
  * **Gaussian Mixture Models (GMM)**
  * **Hierarchical Clustering**
* Model evaluation using:

  * Silhouette Score
  * Cluster stability (bootstrapping)
  * Visual assessments (PCA, t-SNE, dendrogram)
* Cluster profiling and interpretation
* Visualizations: boxplots, PCA scatter, t-SNE, dendrogram

---

### Dataset Features Used

* `Avg_Credit_Limit`
* `Total_Credit_Cards`
* `Total_visits_bank`
* `Total_visits_online`
* `Total_calls_made`

---

### Key Insights

* The optimal number of clusters was determined to be **3**, based on the elbow method and silhouette score.
* **KMeans** yielded the highest silhouette score (~0.52) and produced the most interpretable and stable segments.
* **GMM** and **hierarchical clustering** were tested and compared, but showed lower separation or interpretability.
* **Cluster stability analysis** (via bootstrapping) confirmed the robustness of the chosen segmentation.

---

### Cluster Profiles

* **Cluster 0**: Branch-oriented, moderate credit customers
* **Cluster 1**: Low credit, high call volume users — potentially high service cost
* **Cluster 2**: High-credit, online-active, low-maintenance customers

---

### Tools & Libraries

* Python
* pandas, numpy
* scikit-learn
* matplotlib, seaborn
* scipy, t-SNE

---

### File

* `customer_seg.ipynb`: Complete notebook covering the full clustering pipeline

---

### Applications

* Customer segmentation for financial institutions
* Identifying high-value vs. high-risk customer groups
* Driving personalized marketing and product recommendations
* Supporting churn prediction and customer lifetime value optimization

