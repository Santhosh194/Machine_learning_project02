# Student Exam Performance Predictor

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.3-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.7.2-F7931E?logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render&logoColor=black)

An end-to-end machine learning web application that predicts a student's **maths score** from their background and reading/writing performance.

The project covers the complete lifecycle: exploratory data analysis, modular training pipeline, model comparison, artifact persistence, a Flask web interface, a production-ready Docker image, and deployment on Render.

<!-- TODO: Replace the placeholder below with your deployed Render URL -->
**Live Demo:** https://machine-learning-project02.onrender.com

---

## Project Highlights

- **End-to-end ownership:** data ingestion, preprocessing, model training, evaluation, serving, containerization, and deployment.
- **Model performance:** **R² = 0.880**, **MAE = 4.21**, and **RMSE = 5.39** on a held-out test set.
- **Model comparison:** evaluated nine regression algorithms before selecting a lightweight, interpretable final model.
- **Production-aware serving:** Flask served by **Gunicorn** with pinned runtime dependencies.
- **Containerized:** Python 3.10 slim image running as a **non-root user**, with runtime-only dependencies.
- **Reproducible workflow:** trained preprocessing and model artifacts are serialized and reused at inference time.
- **Cloud deployment:** Docker-based Render Web Service configured to respect Render's `PORT` variable.

---

## Live Demo

> Replace the URL above with your Render service URL after deployment.

| Page | Path | Description |
|---|---|---|
| Home | `/` | Landing page with a link to the predictor |
| Predictor form | `/predictdata` | Collects student details and reading/writing scores |
| Prediction | `POST /predictdata` | Returns the predicted maths score in the web page |

---

## Key Results

Metrics for the saved `artifacts/model.pkl` and `artifacts/preprocessor.pkl`:

| Split | R² | MAE | RMSE |
|---|---:|---:|---:|
| Training (800 rows) | 0.8743 | 4.27 | 5.32 |
| Test (200 rows) | **0.8804** | **4.21** | **5.39** |

Scores are measured in exam points on a 0–100 scale.

### Model Comparison

Nine regressors were compared during experimentation. Hold-out test R² scores from the notebook:

| Model | Test R² |
|---|---:|
| Ridge | 0.8806 |
| **Linear Regression** | **0.8804** |
| Random Forest | 0.8530 |
| CatBoost | 0.8516 |
| AdaBoost | 0.8431 |
| XGBoost | 0.8278 |
| Lasso | 0.8253 |
| K-Nearest Neighbors | 0.7838 |
| Decision Tree | 0.7521 |

**Why Linear Regression?** It was essentially tied with Ridge for the best test performance while remaining simpler and more interpretable. Tree-based models showed clear overfitting — for example, Decision Tree scored 0.9997 on training data but only 0.7521 on test data — while more complex models added cost without better generalization.

---

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.10 |
| Data analysis | pandas, NumPy, Matplotlib, Seaborn |
| Machine learning | scikit-learn, XGBoost, CatBoost |
| Model persistence | pickle, dill |
| Web framework | Flask |
| Production server | Gunicorn |
| Containerization | Docker |
| Deployment | Render |
| Packaging / environment | uv, pip, `requirements.txt`, `requirements-prod.txt` |

---

## Architecture

```mermaid
flowchart LR
    U[User Browser] -->|HTTP form| G[Gunicorn]
    G --> F[Flask app]
    F --> VP[Input validation / CustomData]
    VP --> PP[Preprocessor pipeline]
    PP --> M[Linear Regression model]
    M --> R[Predicted maths score]
    R --> F
    F --> U
```

### Request Flow

1. The user opens the predictor form at `/predictdata`.
2. The form submits student details to `POST /predictdata`.
3. `CustomData` converts the form values into a one-row pandas DataFrame.
4. The saved preprocessor imputes, encodes, and scales the features.
5. The saved regression model predicts the maths score.
6. Flask renders the result on the page.

---

## Dataset

**Source:** [Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) (Kaggle)

| Property | Value |
|---|---|
| Rows | 1,000 |
| Raw columns | 8 (7 features + 1 target) |
| Missing values | 0 |
| Duplicate rows | 0 |
| Target | `math_score` (0–100) |

### Features

| Feature | Type | Example values |
|---|---|---|
| `gender` | Categorical | `female`, `male` |
| `race_ethnicity` | Categorical | `group A` – `group E` |
| `parental_level_of_education` | Categorical | `high school`, `bachelor's degree`, `master's degree`, ... |
| `lunch` | Categorical | `standard`, `free/reduced` |
| `test_preparation_course` | Categorical | `none`, `completed` |
| `reading_score` | Numerical | 0–100 |
| `writing_score` | Numerical | 0–100 |
| `math_score` | Numerical (target) | 0–100 |

### Preprocessing

The saved `ColumnTransformer` applies:

- **Numerical features:** median imputation → `StandardScaler`
- **Categorical features:** most-frequent imputation → `OneHotEncoder` → `StandardScaler(with_mean=False)`

The split uses `test_size=0.2` and `random_state=42`.

---

## Project Structure

```text
MLProject02/
├── app.py                              # Flask application and routes
├── artifacts/
│   ├── model.pkl                       # Trained Linear Regression model
│   ├── preprocessor.pkl                # Fitted preprocessing pipeline
│   ├── train.csv                       # Training split
│   ├── test.csv                        # Test split
│   └── data.csv                        # Raw dataset copy
├── Docker/
│   ├── Dockerfile                      # Production image definition
│   └── requirements-prod.txt           # Pinned runtime dependencies
├── .dockerignore                       # Keeps image build context small
├── notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   ├── 2. MODEL TRAINING.ipynb
│   └── data/stud.csv                   # Original dataset
├── src/
│   ├── components/
│   │   ├── data_ingestion.py           # Train/test split and artifact creation
│   │   ├── data_transformation.py      # Preprocessing pipeline
│   │   └── model_trainer.py            # Model comparison and selection
│   ├── pipeline/
│   │   ├── train_pipeline.py
│   │   └── predict_pipeline.py         # Inference and CustomData
│   ├── exception.py                    # Custom exception handling
│   ├── logger.py                       # Logging configuration
│   └── utils.py                        # Model evaluation and serialization helpers
├── templates/
│   ├── index.html                      # Landing page
│   └── home.html                       # Prediction form and result view
├── requirements.txt                    # Full development/training dependencies
├── pyproject.toml                      # Project metadata and dependencies
└── uv.lock                             # Locked dependency graph
```

---

## Run Locally

### Option 1: Docker (recommended)

**Prerequisites:** Docker Desktop

From the project root:

```powershell
# Build the image
docker build -f Docker/Dockerfile -t mlproject02:render .

# Run the container
docker run --rm --name mlproject02-local -p 5000:10000 mlproject02:render
```

Open:

- Home: http://localhost:5000
- Predictor: http://localhost:5000/predictdata

Useful commands:

```powershell
docker ps                              # running containers
docker logs -f mlproject02-local       # live logs
docker stop mlproject02-local          # stop container
docker images                          # built images
```

`-p 5000:10000` maps port `5000` on the host to port `10000` inside the container. The container also respects a `PORT` environment variable if you want to override it.

### Option 2: Python virtual environment

**Prerequisites:** Python 3.10

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000.

Alternatively, with `uv`:

```powershell
uv sync
uv run python app.py
```

### Retraining (optional)

From the project root on Windows:

```powershell
python -m src.components.data_ingestion
```

This runs data ingestion, preprocessing, and model training, overwriting the artifacts in `artifacts/`.

For experimentation and EDA, open the notebooks in `notebook/` with Jupyter.

---

## Deployment on Render

The service is built from GitHub and deployed as a Docker Web Service on [Render](https://render.com/).

| Setting | Value |
|---|---|
| Runtime | Docker |
| Branch | `main` |
| Root Directory | Leave empty (repo root) |
| Dockerfile Path | `Docker/Dockerfile` |
| Docker Build Context | `.` |
| Docker Command | Leave empty (uses Dockerfile `CMD`) |
| Health Check Path | `/` |
| Environment variables | None required — Render provides `PORT` |

### Production Container Details

- Base image: `python:3.10-slim`
- Runtime dependencies only, pinned to versions compatible with the saved scikit-learn artifacts
- Gunicorn with 1 worker and 4 threads, bound to `0.0.0.0:${PORT:-10000}`
- Non-root `app` user and writable `/app/logs` directory
- No notebooks, virtual environments, or training-only packages copied into the image

Every push to `main` triggers an automatic redeploy on Render.

> On Render's free plan, the instance sleeps after inactivity and takes roughly 30–60 seconds to wake on the next request. This is expected platform behavior, not application downtime.

---

## API Reference

This project serves server-rendered HTML rather than a JSON API.

### `GET /`

Landing page linking to the predictor.

### `GET /predictdata`

Displays the prediction form.

### `POST /predictdata`

Content type: `application/x-www-form-urlencoded`

| Field | Required | Example |
|---|---|---|
| `gender` | Yes | `female` |
| `ethnicity` | Yes | `group B` |
| `parental_level_of_education` | Yes | `bachelor's degree` |
| `lunch` | Yes | `standard` |
| `test_preparation_course` | Yes | `completed` |
| `reading_score` | Yes | `85` |
| `writing_score` | Yes | `90` |

Returns the predictor page with the predicted maths score rendered on a 0–100 scale.

---

## Engineering Decisions

- **Modular pipeline:** data ingestion, transformation, training, and inference are separated into focused components.
- **Serialized artifacts:** preprocessing is fitted only on training data and saved with the model to prevent training/serving skew.
- **Pinned production image:** runtime versions match the environment used to create the pickle artifacts, avoiding scikit-learn version incompatibility.
- **Slim production dependencies:** the Docker image installs only what inference needs, reducing image size and build time.
- **Non-root container:** the app runs as an unprivileged user.
- **Configurable port:** the container binds to `$PORT`, making it portable across Render and local environments.
- **Error handling and logging:** custom exceptions and timestamped logs improve debuggability.

---

## Limitations and Future Improvements

- The dataset contains only 1,000 records, so results should be treated as an educational demonstration rather than a high-stakes predictive tool.
- Demographic features such as gender, race/ethnicity, and parental education can encode historical bias. The model should **not** be used for real admissions, grading, or student evaluation decisions.
- Add automated unit and integration tests for preprocessing, prediction, and HTTP routes.
- Add a JSON API endpoint (e.g., `POST /api/predict`) with schema validation.
- Add CI checks for tests, linting, and Docker builds before deployment.
- Track experiments and model versions with a tool such as MLflow or DVC.
- Add monitoring for prediction latency, input drift, and error rates.

---

## Author

**Santhosh**

- GitHub: [@Santhosh194](https://github.com/Santhosh194)
- Repository: [Machine_learning_project02](https://github.com/Santhosh194/Machine_learning_project02)
