# Short Motivation API

A small FastAPI app that picks a random quote from a list in [app.py](app.py). Each request makes a fresh selection, so repeats are possible.

[Try the deployed endpoint](https://short-motivation-api.onrender.com/quote) · [License](LICENSE)

## Run locally

From the repository root on macOS or Linux, run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
```

## Requests

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/quote
```

| Request | Example response |
| --- | --- |
| `GET /` | `{"message": "Motivation API is running!"}` |
| `GET /quote` | `{"quote": "Never give up."}` |

To add a quote, edit the `quotes` list in [app.py](app.py). Keep at least one entry so the endpoint can pick a result.
