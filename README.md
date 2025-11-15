# Recommendation System Project

## Overview

**Google Drive Dataset & Model Files:**
All required `.pkl` model files and datasets are available in one folder:
[https://drive.google.com/drive/folders/155UaKgS49wU526REtbeAyrZoyjhyvbM8?usp=sharing](https://drive.google.com/drive/folders/155UaKgS49wU526REtbeAyrZoyjhyvbM8?usp=sharing)

Download the following from the link:

* `movies.pkl`
* `similarity.pkl`
* Dataset files (`tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`)

Place these files inside `models/` or `data/` folders accordingly.

This repository contains the code & frontend for a movie recommendation system. Large files (dataset, trained `.pkl` models) are **not stored** in this repo — instead they are shared via Google Drive links. Follow the instructions below to set up and run the project locally.

---

## Repository structure (example)

```
├─ .ipynb_checkpoints/
├─ .vscode/
├─ app.py
├─ Archive.zip
├─ movies.pkl           # **NOT included** in repo — download from Drive
├─ recommendation.html  # open with Live Server or local HTTP server
├─ recommendation.css
├─ similarity.pkl       # **NOT included** in repo — download from Drive
├─ tmdb_5000_credits.csv # optional (ignored if large)
├─ tmdb_5000_movies.csv  # optional (ignored if large)
├─ requirements.txt
├─ README.md
```

---

## What you must download (place these in the project root or `data/` and `models/` folders)

* `movies.pkl` (model / preprocessed data)
* `similarity.pkl` (model for similarity calculations)
* Dataset files (if needed): `tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`

> **Place downloaded files in** `./models/` or `./data/` (create these folders) and update any file paths in the code if needed.

### Google Drive link (all required files included in one folder):

**Dataset & Model Files Folder:**
[https://drive.google.com/drive/folders/155UaKgS49wU526REtbeAyrZoyjhyvbM8?usp=sharing](https://drive.google.com/drive/folders/155UaKgS49wU526REtbeAyrZoyjhyvbM8?usp=sharing)

Download the following from this folder:

* `movies.pkl`
* `similarity.pkl`
* Dataset files (`tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`)

Place downloaded files inside `models/` or `data/` as needed.

---

## Option A — Manual download (recommended)

1. Open each Google Drive link in your browser.
2. Click **Download**.
3. Move the downloaded files into the project folder, e.g. `models/` or `data/`.

---

## Option B — Automated download using `gdown` (preferred for reproducibility)

1. Install `gdown` (one-time):

```bash
pip install gdown
```

2. Use the file ID to download directly. Example (replace `FILE_ID`):

```bash
# create folders
mkdir -p models data
# download files
gdown --id FILE_ID_FOR_movies.pkl -O models/movies.pkl
gdown --id FILE_ID_FOR_similarity.pkl -O models/similarity.pkl
gdown --id FILE_ID_FOR_dataset_zip -O data/dataset.zip
unzip data/dataset.zip -d data/
```

> How to find `FILE_ID`: When the Drive share URL is `https://drive.google.com/file/d/1AbCdeF.../view?usp=sharing`, the `1AbCdeF...` part is the file ID.

---

## Run the Python backend (if you have `app.py`)

1. Create a virtual environment and install dependencies:

```bash
python -m venv venv
# activate venv (Windows)
# venv\Scripts\activate
# activate venv (Mac/Linux)
source venv/bin/activate
pip install -r requirements.txt
```

2. Run the app (example):

```bash
python app.py
```

3. Open the URL shown in the terminal (commonly `http://127.0.0.1:5000` or `http://localhost:5000`).

> If `app.py` is Flask-based, ensure it loads models from `models/` (update file paths if necessary):

```python
movies = pickle.load(open('models/movies.pkl','rb'))
similarity = pickle.load(open('models/similarity.pkl','rb'))
```

---

## Open `recommendation.html` with Live Server

### Using VS Code Live Server extension

1. Install **Live Server** extension in VS Code (by Ritwick Dey).
2. Right-click `recommendation.html` in the Explorer → **Open with Live Server**.
3. The file will open in your browser at `http://127.0.0.1:5500/recommendation.html` (or similar).

### Alternative — Use Python HTTP server

If you don't have Live Server, run a simple HTTP server from the project root:

```bash
# Python 3
python -m http.server 8000
```

Open `http://localhost:8000/recommendation.html` in your browser.

> **Important:** If your `recommendation.html` expects API calls to `app.py` (AJAX to `localhost:5000`), you must run the backend and ensure CORS is allowed or serve both frontend & backend appropriately.

---

## Example `requirements.txt` (create if missing)

```
flask
pandas
numpy
scikit-learn
gdown
requests
```

Adjust versions as needed.

---

## `.gitignore` recommended contents

```
# Virtual environment
venv/

# Python cache
__pycache__/
*.py[cod]

# Jupyter
.ipynb_checkpoints/

# Models & data (do NOT commit large files)
models/
data/
*.pkl
*.h5
*.pt
*.pth
*.csv
*.zip
*.mp4

# VS Code
.vscode/

# Archive
Archive.zip
```

---

## Helpful tips

* Do **not** upload `*.pkl` or raw datasets to GitHub. Use Drive, Hugging Face, or cloud storage.
* Provide clear download instructions and scripts in your README so collaborators can reproduce your environment.
* Keep the repository code-light: code, notebooks (small), HTML/CSS/JS, and instructions — host heavy binary assets externally.

---

If you want, I can:

* Replace the placeholder Drive links with your actual Drive file IDs and generate a `download_files.sh` script.
* Create a `requirements.txt` from your current environment.
* Produce a small Flask example showing how to load models from `models/`.
