# Handwritten Notes Digitization & Search API

This project provides a **FastAPI** microservice to digitize handwritten medical notes, index them using **FAISS**, and search notes via a REST API.

## Features
- Digitizes handwritten notes using OCR (e.g., AWS Textract/GCP Document AI)
- Cleans and stores extracted text in a FAISS vector database
- Simple search API to query notes by keyword

## Project Structure
```
.
├── app/
│   ├── main.py              # FastAPI application
│   ├── requirements.txt     # Python dependencies
│   └── models/              # FAISS index + metadata
├── Dockerfile               # Docker image configuration
└── README.md
```

## Local Setup

1. Clone this repository:
```bash
git clone <your_repo_url>
cd handwritten-notes-api
```

2. Create a virtual environment and install dependencies:
```bash
python -m venv venv
source venv/bin/activate   # (Linux/Mac)
venv\Scripts\activate    # (Windows)
pip install -r app/requirements.txt
```

3. Run the FastAPI server:
```bash
uvicorn app.main:app --reload
```
Access the API at: [http://127.0.0.1:8000](http://127.0.0.1:8000)

## Docker Deployment

1. Build Docker image:
```bash
docker build -t handwritten-notes-api .
```

2. Run Docker container:
```bash
docker run -p 8080:8080 handwritten-notes-api
```
API will be available at: [http://localhost:8080](http://localhost:8080)

## API Endpoint

### Search Notes
`GET /search`  
Query Parameters:
- `q`: Keyword to search
- `k`: Number of results (default 5)

Example:
```
http://127.0.0.1:8000/search?q=chest%20pain&k=5
```

## Cloud Deployment (Optional)
You can deploy this container to **GCP Cloud Run** or **AWS ECS/Lambda** using their free tier services.
