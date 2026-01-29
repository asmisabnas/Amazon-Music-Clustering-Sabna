# 🎵 Amazon Music Clustering – Sabna Asmi S


An unsupervised learning project that groups Amazon Music tracks into clusters based on audio features.  
Models like **K-Means** and **DBSCAN** are applied to automatically discover genres or moods without labels.

---

## 📋 Contents
- Problem Overview  
- Use Cases  
- Features  
- Tech Stack  
- Project Files  
- Setup & Installation  
- How to Run  
- Methodology  
- Results & Insights  
- Deployment  

---

## 📂 Project Files
- `app.py` → Streamlit app for interactive clustering  
- `kmeans_model.pkl` → trained KMeans model  
- `scaler.pkl` → preprocessing scaler  
- `final_clustered_songs.csv` → clustered dataset  
- `single_genre_artists.csv` → supporting dataset  
- `README.md` → documentation  

---

## ⚙️ Setup & Installation
```bash
pip install -r requirements.txt

▶️ How to Run
bash
streamlit run app.py
Open browser at http://localhost:8501.

📊 Methodology
Preprocessing with StandardScaler

Clustering using KMeans & DBSCAN

Dimensionality reduction with PCA

Visualization of clusters in 2D space

🎯 Results & Insights
Cluster 0 → Chill Acoustic

Cluster 1 → Party Tracks

Cluster 2 → Rap / Live Recordings

👤 Author
SABNA ASMI S  
Data Science & Machine Learning Enthusiast

LinkedIn: https://www.linkedin.com/in/asmi-sabna/

⭐ If you found this project helpful, please give it a star!
