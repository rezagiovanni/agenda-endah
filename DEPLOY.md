# Deploy Guide

## Prerequisites
- Google Cloud SDK
- Docker
- Node.js 22

## Deploy to Cloud Run

gcloud builds submit --tag asia-southeast2-docker.pkg.dev/data-gym-480909/agenda-endah/web:latest
gcloud run deploy agenda-endah --image asia-southeast2-docker.pkg.dev/data-gym-480909/agenda-endah/web:latest --region asia-southeast2 --allow-unauthenticated

## Environment Variables
- PORT=8080
- DATA_BUCKET=agenda-endah-data

## Data Files (GCS)
- gs://agenda-endah-data/data/shortcut.json
- gs://agenda-endah-data/data/jadwal.json
- gs://agenda-endah-data/data/todo.json
- gs://agenda-endah-data/data/reminder.json
- gs://agenda-endah-data/data/siswa.json
- gs://agenda-endah-data/data/absen.json
- gs://agenda-endah-data/data/notes.json
- gs://agenda-endah-data/data/widget_order.json