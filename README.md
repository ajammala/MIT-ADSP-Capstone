# 🎵 Music Recommendation System

### MIT Applied Data Science Program --- Capstone Project

**By: Guru Sarana Aditya J**

## 📌 Overview

This repository contains my Capstone Project for the **MIT Professional
Education --- Applied Data Science Program (ADSP)**.\
The project focuses on building a **personalized music recommendation
system** using the **Million Songs Dataset**, exploring multiple
recommendation algorithms, performance evaluation, and building a hybrid
ensemble model that produces high-quality recommendations even under
sparse or cold-start conditions.

The repo includes:\
- ✔️ **Milestone submission notebook**\
- ✔️ **Final capstone submission notebook**\
- ✔️ **Final presentation PDF**

------------------------------------------------------------------------

## 🚀 Goal of the Project

Music platforms face **choice overload**, where users struggle to find
relevant songs among millions of options.

The goal was to:\
- Predict user-song affinity\
- Compare different collaborative filtering algorithms\
- Build a **hybrid recommender** with improved accuracy\
- Propose deployment & business impact strategies

------------------------------------------------------------------------

## 📂 Repository Structure

    /
    ├── Music_Recommendation_System_Full_Code_GuruSaranaAdityaJ - Milestone.html
    ├── Music_Recommendation_System_Full_Code_GuruSaranaAdityaJ - Capstone.html
    ├── Music_Recommendation_System_Presentation_GuruSaranaAdityaJ.pdf
    ├── README.md   ← (this file)

------------------------------------------------------------------------

## 🧠 Data Used

-   **Million Songs Dataset (Taste Profile subset)**
    -   Millions of user--song interactions\
    -   Highly sparse matrix\
    -   Contains cold‑start limitations

------------------------------------------------------------------------

## 🧩 Methods & Models Explored

### 1. **User-User Collaborative Filtering**

### 2. **Item-Item Collaborative Filtering**

### 3. **SVD (Matrix Factorization)**

### 4. **Co-clustering**

### 5. **Content-Based Filtering (TF‑IDF)**

------------------------------------------------------------------------

## 🔀 Hybrid Ensemble Model

A blended model combining:

    Score = w1 * UserUser + w2 * ItemItem + w3 * SVD + w4 * ContentBased

------------------------------------------------------------------------

## 📊 Key Results

  Model              RMSE        Precision@30
  ------------------ ----------- --------------
  **Item-Item CF**   **0.436**   **0.854**
  User-User CF       1.013       0.441
  SVD                0.992       0.418
  Co-clustering      0.957       0.452

------------------------------------------------------------------------

## 🏗️ Deployment Strategy

-   Nightly retraining\
-   Cache similarity matrices\
-   Expose hybrid API\
-   A/B testing\
-   Expected improvement: **+3--7% plays/session**

------------------------------------------------------------------------

## 🖥️ Files Included

-   Milestone submission\
-   Capstone submission\
-   Final presentation PDF

------------------------------------------------------------------------

## 🧪 How to Reproduce

    pip install numpy pandas scikit-learn scipy matplotlib seaborn
    pip install implicit
    pip install scikit-surprise

------------------------------------------------------------------------

## 📌 Next Steps

-   Deep learning recommenders\
-   RL-based re-ranking\
-   Audio embeddings (librosa)\
-   FastAPI deployment

------------------------------------------------------------------------

## 🙌 Acknowledgements

Completed as part of the **MIT Professional Education --- ADSP**.
