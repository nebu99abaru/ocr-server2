# OCR Server with Metadata Extraction

This project is a scalable Dockerized OCR microservice using FastAPI, Celery, Redis, Tesseract (via OCRmyPDF), and Pillow.

## Features

- Accepts PDFs and images (JPG, PNG, etc.)
- Detects scanned vs. native PDFs
- Splits OCR results by page
- Calculates per-page confidence scores
- Returns structured JSON results
- Built-in job queue (Celery + Redis)

## Installation (Ubuntu Server)

### Prerequisites

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
```

### Setup

1. Upload the contents of this project to your Ubuntu server (e.g., `/opt/ocr-server`)
2. From the project root directory, run:

```bash
docker-compose up --build -d
```

3. Access the API on: `http://<your-server-ip>:8000`

## API Endpoints

- `POST /upload` - Upload a PDF or image
- `GET /status/{job_id}` - Check processing status
- `GET /result/{job_id}` - Get OCR result & metadata

## Notes

- Results are saved under `data/results/{job_id}.json`
- Requires Tesseract and OCRmyPDF (included in Docker)

