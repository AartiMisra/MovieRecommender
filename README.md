# movie-reccomendation-system

CineMatch — Movie Recommendation Engine

A content-based movie recommendation system that suggests the top-5 most similar movies to any given title, using natural language processing on movie metadata and cosine similarity — deployed as an interactive web app with real-time poster fetching via the TMDB API.

Live Demo: https://movierecommender-jetvfcycm8bhfj3ly4fum7.streamlit.app/


Overview

With tens of thousands of movies available on any platform, deciding what to watch next is harder than it sounds — this is the classic "choice overload" problem. CineMatch solves this with a content-based recommendation engine: given a movie you like, it analyzes the movie's genres, plot keywords, cast, and director, and recommends the 5 most similar titles — without needing any user rating history.

Unlike collaborative filtering (which relies on "users who liked X also liked Y"), CineMatch works purely from a movie's content, meaning it can recommend relevant titles even for niche movies with little user interaction data.

Features

• Instant top-5 recommendations for any movie in the dataset
• Recommendations based on genre, plot keywords, cast, and director similarity — not just genre matching
• Live poster fetching via the TMDB API for a polished, visual UI
• Precomputed similarity matrix for near-instant lookup at runtime
• Simple, interactive Streamlit web interface — no frontend code required
• Cached/pickled model artifacts for fast app startup

Tech Stack

• Language: Python
• Data Processing: Pandas, NumPy
• ML / NLP: Scikit-learn (CountVectorizer, cosine_similarity)
• Web App / Deployment: Streamlit
• External Data: TMDB (The Movie Database) API
• Data Storage: Pickled .pkl model artifacts

How It Works

CineMatch follows a content-based filtering approach using a Bag-of-Words model and cosine similarity:

Raw TMDB Dataset (movies + credits) → Merge datasets on movie ID → Select relevant features (genres, keywords, cast, crew, overview) → Parse stringified JSON columns into clean Python lists → Keep top 3 cast members plus director only → Remove spaces within names (e.g. "Tom Holland" becomes "TomHolland") → Merge all features into a single "tags" column → Lowercase and stem the text using NLTK's PorterStemmer → Vectorize tags using CountVectorizer, Bag-of-Words, top 5000 words → Compute pairwise cosine similarity across all movies → For a queried movie, sort similarity scores and return the top 5 → Fetch posters live via TMDB API and render them in the Streamlit UI

Why these specific choices:

• Bag-of-Words over TF-IDF: simpler and sufficiently distinctive for a metadata-based vocabulary, since genres, cast, and keywords are already fairly unique per movie.
• Cosine similarity over Euclidean distance: normalizes for differing tag-vector lengths and measures similarity in direction, not magnitude.
• Precomputed similarity matrix: avoids recomputing similarity per request, turning each recommendation lookup into a fast sort-and-slice operation.
• Streamlit over Flask/Django: enables a working interactive UI directly from the Python ML pipeline, with no separate frontend code needed.

Project Structure

cinematch/

• data/ — tmdb_5000_movies.csv, tmdb_5000_credits.csv
• notebooks/model_building.ipynb — data cleaning, feature engineering, model building
• artifacts/movie_list.pkl — preprocessed movie metadata
• artifacts/similarity.pkl — precomputed cosine similarity matrix
• app.py — Streamlit application
• requirements.txt

Usage

Select or search for a movie from the dropdown, click "Recommend," and view the top 5 similar movies complete with posters fetched live from TMDB.

Example

Input: The Dark Knight
Output: Batman Begins, The Dark Knight Rises, Batman, Sin City, V for Vendetta
(Exact results depend on the dataset and vocabulary at build time.)

Limitations

• Cold-start problem: new movies with sparse metadata get weaker recommendations.
• No personalization: the same movie always yields the same recommendations for every user; it doesn't learn individual taste.
• No quality or popularity weighting: an obscure, low-rated movie can rank highly purely on tag overlap.
• Semantic blindness: Bag-of-Words matches exact words only, so synonyms like "funny" and "hilarious" aren't recognized as related.
• Scalability: the similarity matrix is O(n squared) in size, which becomes costly for very large datasets.

Future Improvements

Hybrid recommender combining content-based and collaborative filtering using real user ratings; replacing Bag-of-Words with TF-IDF or semantic embeddings like Sentence-BERT for better contextual matching; adding rating or popularity-aware re-ranking of results; migrating from local pickle files to a proper backend and database for scalability; and using approximate nearest-neighbor search such as FAISS for large-scale deployment.
