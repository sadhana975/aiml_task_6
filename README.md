# 🌸 KNN Classification on Iris Dataset

This project demonstrates **K-Nearest Neighbors (KNN)** classification on the famous **Iris dataset**.  
It compares performance for different values of **K** and visualizes the decision boundaries.

---

## 📂 Dataset
- Source: `sklearn.datasets.load_iris()`
- Classes: 
  - Setosa
  - Versicolor
  - Virginica
- Features used for visualization:  
  - **Sepal Length**  
  - **Sepal Width**  
  (Only first 2 features are used to plot 2D decision boundaries)

---

## ⚙️ Steps
1. Load dataset and create a DataFrame.  
2. Normalize features using **StandardScaler**.  
3. Split into **train (70%)** and **test (30%)** sets.  
4. Train **KNN models** with different `k` values: [1, 3, 5, 7, 9].  
5. Evaluate models using:  
   - Accuracy  
   - Confusion Matrix  
6. Visualize **decision boundaries** using:  
   - Custom matplotlib function  
   - `mlxtend.plotting.plot_decision_regions`  

---

## 📊 Results
- Best accuracy observed: **~75% (K=5)**  
- Example confusion matrix (K=5):  
