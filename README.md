# 🎬 Movie Recommendation System (Mini-Project)

Simple content-based movie recommender system using Python and scikit-learn, built as a hands-on learning project.

---

## 📚 What I Learned

- **How to install and use Python libraries** (`pandas`, `scikit-learn`, etc.)
- The role of functions like **`TfidfVectorizer`** and **`.fit_transform()`** in converting text data into vectors.
- How **cosine similarity** can be used to measure how alike two movies are.
- End-to-end workflow: loading a dataset, extracting features, and recommending the most similar movies to a given title.
- Running and testing with a **small sample movie dataset** for practice.

---

## 🛠️ Tech Stack

- Python 3.x
- pandas
- scikit-learn

---

## 🚀 How It Works

1. Loads a movie dataset with columns like `title`, `genres`, etc.
2. Combines these columns to create a `features` column for each movie.
3. Uses **TF-IDF vectorization** to convert movie features into numerical vectors.
4. Calculates **cosine similarity** to find movies with the most similar content.
5. Given a movie title, shows the top similar movies as recommendations.

---

## 🖥️ How to Run

1. **Clone the repo:**
2. **Install dependencies:**
    ```
    pip install pandas scikit-learn
    ```
3. **Run the script:**  
    You can use Jupyter Notebook or Python script.
    ```
    python movie_recommender.py
    # or open and step through movie_recommender.ipynb
    ```

---

## 📝 Example Usage

print(recommend("Toy Story (1995)"))

Output: ['Toy Story 2 (1999)', 'Toy Story 3 (2010)', 'Toy, The (1982)', "We're Back! A Dinosaur's Story (1993)", 'Now and Then (1995)']
text
_Recommends movies most similar to "Toy Story" based on combined content features._

---

## 📦 Dataset

- Used a small test dataset (sample CSV included or described) for building and running initial logic.
- You can swap in any larger movie CSV (like [MovieLens](https://grouplens.org/datasets/movielens/)) for more results.

---

## 💡 Next Steps

- Expand features (add plot, directors, actors).
- Try collaborative filtering for user-personalized recommendations.
- Experiment with more advanced similarity measures or web deployment.

---

*This project was built to practice data science workflow, vectorization, and similarity computation in Python!*
