# 📊 Social Media Engagement Analysis

An Exploratory Data Analysis (EDA) project analyzing **12,000+ social media posts** across major platforms using **Python, Pandas and NumPy**. This project uncovers key engagement patterns, platform performance, top-performing content categories and audience sentiment trends.

---

## 📁 Project Structure

```text
social-media-engagement-analysis/
├── src/
│   └── social-media-engagement-analysis.ipynb   # Main Jupyter Notebook with Python code & analysis
├── Social Media Engagement Dataset.csv          # Raw dataset (12,000 rows × 29 columns)
└── README.md                                    # Project documentation
```

---

## 🛠️ Tools & Technologies Used

* **Python 3**
* **Pandas** – Data loading, grouping, aggregation and filtering
* **NumPy** – Numerical computations, standard deviation and conditional segmentation (`np.where`)
* **JupyterLab** – Interactive development environment

---

## 🔍 Key Insights & Findings

Based on the analysis of **12,000 social media posts** across **5 platforms** (Instagram, Twitter, Reddit, YouTube and Facebook):

* **Post Volume Leader:** **YouTube** has the highest post count (**2,436 posts**), closely followed by Facebook (**2,431**) and Twitter (**2,406**).
* **Highest Average Engagement:** **Instagram** leads in average total engagement per post (**~4,046.41** interactions), followed by Reddit (**~4,007.65**) and YouTube (**~4,006.89**).
* **Engagement Rate:** **Instagram** achieves the highest average engagement rate (**0.287**) with Facebook (**0.286**) right behind.
* **Likes & Comments Breakdown:**
  * **Total Likes Across All Platforms:** `29,888,643`
  * **Most Liked Platform:** **Facebook** (`6,133,107` total likes)
  * **Most Commented Platform:** **YouTube**
  * **Highest Average Impressions:** **YouTube**
* **Top Content Category:** **Pricing** is both the most frequently posted topic (`2,046` posts) and the category generating the highest total shares.
* **Engagement Segmentation:** Posts were categorized into **High Engagement** and **Low Engagement** tiers using the dataset's median engagement threshold.

---

##  How to Run This Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/md-zihad-coder/social-media-engagement-analysis.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd social-media-engagement-analysis
   ```
3. **Install required libraries:**
   ```bash
   pip install pandas numpy jupyterlab
   ```
4. **Launch JupyterLab and open the notebook:**
   ```bash
   jupyter lab
   ```
   Open `src/social-media-engagement-analysis.ipynb` and run the cells.

---

## 🔮 Future Improvements

* Add data visualizations using **Matplotlib** and **Seaborn** (bar charts, heatmaps and hourly trend plots).
* Build a Machine Learning classification model to predict whether a post will achieve **High** or **Low** engagement.

---

## 👤 Author

**MD Zihad Islam**  
GitHub: [@md-zihad-coder](https://github.com/md-zihad-coder)
