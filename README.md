# 🎬 Movie Recommendation System

Welcome to the **Movie Recommendation System**! This intelligent app helps you discover movies tailored to your taste using the power of machine learning and real-time data from TMDB. Whether you’re a film buff or just looking for something fun to watch, this app provides personalized recommendations in a visually engaging interface.

![Movie Recommender System Screenshot](https://image.tmdb.org/t/p/w500/your_example_poster.jpg)

---

## 🚀 Features

- **Personalized Movie Recommendations:**  
  Suggests movies similar to your favorites using content-based filtering and cosine similarity.

- **Interactive Web App:**  
  Built with [Streamlit](https://streamlit.io/), you get a responsive, user-friendly UI for seamless exploration.

- **Live Movie Posters:**  
  Fetches and displays movie posters in real-time using the [TMDB API](https://www.themoviedb.org/documentation/api).

- **Top-5 Suggestions:**  
  Instantly see five visually rich recommendations for any movie you select.

---

## 🛠️ Technologies Used

- **Python 3**
- **Streamlit** for the web application UI
- **Pandas** for data handling
- **Pickle** for data serialization
- **Requests** for API calls
- **TMDB API** for fetching movie posters

---

## 🧠 How Does It Work?

1. **Cosine Similarity:**  
   The app uses a precomputed similarity matrix (based on movie metadata) to find and rank movies similar to your selection.

2. **Poster Fetching:**  
   Whenever you select a movie, the app calls the TMDB API to fetch poster images for each recommendation.

3. **Interactive Display:**  
   Recommendations and posters are shown side-by-side in a modern, columnar layout.

---

## 🖥️ Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Anshu-312/Movie-Recommendation-System.git
   cd Movie-Recommendation-System
   ```

2. **Install required packages:**
   ```bash
   pip install streamlit pandas requests
   ```

3. **Run the app:**
   ```bash
   streamlit run app.py
   ```

4. **Select a movie** from the dropdown and click "Show Recommendation" to get your personalized suggestions!

---

## 📁 Repository Structure

- `app.py` - Main application logic and UI
- `movie_list.pkl` - Serialized movie metadata
- `similarity.pkl` - Precomputed similarity matrix
- `login.html` - (Legacy) Login template
- `notebook*.ipynb` - Data analysis and modeling notebooks

---

## 🌟 Demo

Try the app and discover your next favorite film!

---

## 🤝 Contributing

Contributions and suggestions are welcome! Open a pull request or start a discussion to make this project even better.

---

## 📜 License

This project is licensed under the MIT License.

---

**Built with ❤️ by [Anshu-312](https://github.com/Anshu-312)**
