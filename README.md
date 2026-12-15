# Hello World MLOps

A minimal MLOps starter: train a model, save it with its metrics, serve it through a Flask API, containerise it with Docker, and train it in CI on every push.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## What it does

| Piece | File |
|---|---|
| Train a logistic regression on the Iris dataset, save `artifacts/model.pkl` and `artifacts/metrics.json` | `train.py` |
| Serve predictions over HTTP (trains first if no model exists) | `app.py` |
| Predict from the command line | `run_model.py` |
| Container image (Python 3.12 slim) | `Dockerfile` |
| CI: install dependencies, train on Python 3.11 and 3.12 and upload the artifacts | `.github/workflows/ci.yml` |

The saved metrics file reports test accuracy 1.0 on a 20% hold-out of Iris (30 samples). Iris is an easy, tiny dataset, so this number says nothing about real-world performance. The project demonstrates the pipeline, not the model.

## Run it

```bash
pip install -r requirements.txt
python train.py
python app.py                      # http://localhost:5001
```

```bash
curl -X POST http://localhost:5001/predict -H "Content-Type: application/json" -d '{"features": [5.1, 3.5, 1.4, 0.2]}'
python run_model.py --input "[5.1, 3.5, 1.4, 0.2]"
```

With Docker:

```bash
docker build -t hello-world-mlops .
docker run -p 5001:5001 hello-world-mlops
```

## API

| Endpoint | Description |
|---|---|
| `GET /health` | `{"status": "ok"}` |
| `POST /predict` | body `{"features": [4 numbers]}`, returns `{"prediction": class_id}` |

## Known issue

A Python virtual environment (`vinny1/`) is committed to the repository. It should not be tracked and accounts for most of the repository size. The `.gitignore` now excludes it, but the existing files remain tracked until they are removed in a separate, approved cleanup.
