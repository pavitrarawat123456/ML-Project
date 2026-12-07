# YouTube Trending Page Analysis

This machine learning project analyzes YouTube trending-video data to understand patterns in video popularity and category trends across multiple countries. The analysis is implemented in `ML_Project_code.ipynb`, with country-specific YouTube category mappings supplied through the `*_category_id.json` files.

## Project Overview

The project explores video metadata such as category, views, likes, dislikes, comments, publishing details, and engagement-related attributes. It uses data analysis and machine learning techniques to identify patterns and compare predictive models, including Decision Tree and Support Vector Machine (SVM) algorithms.

## Repository Contents

- `ML_Project_code.ipynb` — Jupyter Notebook containing data loading, preprocessing, exploration, visualization, model development, and evaluation.
- `DE_category_id.json`, `FR_category_id.json`, `GB_category_id.json`, `JP_category_id.json`, `KR_category_id.json`, `MX_category_id.json`, `RU_category_id.json`, and `US_category_id.json` — category metadata for different countries.
- `PavitraRawat_230968216_MLProject_Report.docx` — detailed project report. The report file is large and may take longer to download or preview on GitHub.

## Analysis and Algorithms

The notebook performs exploratory data analysis and applies machine learning algorithms to classify or predict trends in the YouTube data. Key algorithms used or discussed include:

- **Decision Tree** — builds an interpretable tree-based model for classifying or predicting video-related outcomes.
- **Support Vector Machine (SVM)** — learns a decision boundary in feature space and compares linear or non-linear performance where applicable.
- Additional preprocessing and model-evaluation steps may include handling missing values, encoding categories, scaling features, splitting training and testing data, and measuring model performance.

## Dataset

The project uses YouTube trending datasets organized by country. Each dataset corresponds to one of the countries represented in the repository. Category ID JSON files map numeric category identifiers to readable YouTube category names.

## Running the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/noskills991/ML-Project.git
   cd ML-Project
   ```

2. Install Jupyter and the Python packages required by the notebook, such as pandas, NumPy, scikit-learn, and visualization libraries.

   ```bash
   pip install jupyter pandas numpy scikit-learn matplotlib seaborn
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `ML_Project_code.ipynb` and run the cells in order.

## Project Report

The complete written report is available in [`PavitraRawat_230968216_MLProject_Report.docx`](PavitraRawat_230968216_MLProject_Report.docx). It contains the detailed methodology, results, discussion, and project findings. Because this file is relatively large, opening it directly from GitHub may be slow.
