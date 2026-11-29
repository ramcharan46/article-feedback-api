# Article Feedback API — PRO-C141

Loads an article catalog from CSV and exposes endpoints to retrieve an article and mark it liked or unliked.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Use `GET /get-article`, `POST /liked-article` or `POST /unliked-article`. Feedback is stored in process memory.

```sh
python -m pip install flask
python Main.py
```

## Repository contents

- [Main.py](Main.py)
- [articles.csv](articles.csv)
