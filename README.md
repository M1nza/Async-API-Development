# Asynchronous Document Job API

A FastAPI and Streamlit demo that shows how a request can return a job ID immediately while a background task updates the job's status.

```mermaid
flowchart LR
    A["Streamlit form or API client"] --> B["POST /upload"]
    B --> C["In-memory job store"]
    B --> D["FastAPI background task"]
    D -->|"Marks job processed"| C
    A --> E["GET /status/{job_id}"]
    E --> C
```

## Run the API locally

From the repository root, install the dependencies and start Uvicorn.

```sh
python -m pip install -r requirements.txt
python -m uvicorn main:app
```

Open the interactive API documentation at `http://127.0.0.1:8000/docs`. Submit the following body to `POST /upload`, then use the returned `job_id` with `GET /status/{job_id}`.

```json
{"id":"demo","type":"Text","content":{"text":"Example document"}}
```

| File | Role |
| --- | --- |
| [main.py](main.py) | FastAPI routes, in-memory jobs and the simulated three-second task |
| [models.py](models.py) | Pydantic request schema and job status object |
| [app.py](app.py) | Streamlit form that polls once per second |
| [appreq.txt](appreq.txt) | Frontend dependencies |

To run the frontend, use `python -m pip install -r appreq.txt` and `python -m streamlit run app.py`. The checked-in frontend targets a Render backend. Use the local API documentation for a self-contained demo of the API.

This prototype accepts JSON. The document type is a label, and the background task simulates processing with a delay. Job status is process-local and disappears on restart, so the local demo uses a single worker.
