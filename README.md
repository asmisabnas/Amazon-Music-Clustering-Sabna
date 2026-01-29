

🎵 Amazon Music Clustering
https://img.shields.io/badge/Python-3.8%2B-blue  
https://img.shields.io/badge/scikit--learn-1.0%2B-orange  
https://img.shields.io/badge/Streamlit-1.0%2B-red

An unsupervised learning project that groups Amazon Music tracks into clusters based on audio features. Models like K-Means and DBSCAN are applied to automatically discover genres or moods without labels.

📋 Contents
Problem Overview

Use Cases

Features

Tech Stack

Project Files

Setup & Installation

How to Run

Methodology

Results & Insights

Deployment


🎯 Problem Overview
Millions of songs exist on Amazon Music. Manual genre tagging is impractical. This project uses clustering to automatically organize tracks into meaningful groups (genres/moods) based purely on audio characteristics.

💼 Use Cases
Playlist generation based on similarity

Song recommendation systems

Artist/producer competitive analysis

Market segmentation for streaming platforms

✨ Features
Data preprocessing & scaling

K-Means + DBSCAN clustering

Elbow method & silhouette score for cluster selection

PCA visualization for 2D plots

Models saved (.pkl) for reuse

Streamlit app for interactive predictions

🛠 Tech Stack

Python 3.8+

Pandas, NumPy, scikit-learn

Matplotlib for visualization

Streamlit for deployment

📁 Project Files
Code
amazon-music-clustering/
├── amazon_music.ipynb        # Notebook with analysis
├── amazon_app.py             # Streamlit app
├── single_genre_artists.csv  # Dataset
├── kmeans_model.pkl          # Trained model
├── scaler.pkl                # Scaler object
├── final_clustered_songs.csv # Clustered output
└── README.md                 # Documentation

Steps

1. Clone the repository

git clone https://github.com/Deepak-Manian/amazon-music-clustering.git
cd amazon-music-clustering

2. Install required packages

pip install pandas numpy scikit-learn matplotlib joblib streamlit

3. Verify dataset Ensure single_genre_artists.csv is in the project directory.


💻 Usage
Run notebook: jupyter notebook amazon_music.ipynb

Run app: streamlit run amazon_app.py

🔬 Methodology

Load dataset & preprocess features

Apply StandardScaler

Select optimal clusters (Elbow + Silhouette)

Train K-Means (k=3) and DBSCAN

Visualize with PCA

Save models & clustered data

🎵 Cluster Insights

Cluster 0: Chill Acoustic
Mood: Relaxing, calm, introspective
Audio Profile:
Low energy and loudness
High acousticness
Low tempo
Use Case: Background music, study playlists, meditation

Cluster 1: Party Tracks
Mood: Energetic, upbeat, positive
Audio Profile:
High danceability and energy
High valence (positive)
High tempo
Use Case: Workout playlists, parties, dance clubs

Cluster 2: Rap/Live Recordings
Mood: Vocal-heavy, dynamic, live atmosphere
Audio Profile:
High speechiness
High liveness
Medium-high energy
Use Case: Hip-hop playlists, live concert recordings, spoken word


📊 Results

Cluster 0: Acoustic/Chill

Cluster 1: Party/Energetic

Cluster 2: Rap/Live recordings

🌐 Deployment
Streamlit app allows real‑time predictions with sliders for audio features. Outputs cluster label + PCA visualization.

👤 Author 
SABNA ASMI S 
Data Science & Machine Learning Enthusiast
LinkedIn: (https://www.linkedin.com/in/asmi-sabna/)

⭐ If you found this project helpful, please give it a star
