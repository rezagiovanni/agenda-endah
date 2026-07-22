# Agenda Endah

Buku agenda pribadi Endah Saputri - Dashboard guru dengan fitur:
- Jadwal mengajar
- Kelas & siswa
- Todo list
- Reminder
- Shortcut
- Absensi
- Catatan wali kelas

## Deploy

Service ini deploy di Google Cloud Run:
- Service: agenda-endah
- Region: asia-southeast2
- URL: https://agenda-endah-816891501188.asia-southeast2.run.app

## Development

npm install
npm run dev

## Build

npm run build

## Data Storage

Data disimpan di Google Cloud Storage bucket:
- Bucket: gs://agenda-endah-data/
- Path: data/
- Files: shortcut.json, jadwal.json, todo.json, etc.

## Cloud Build

Deploy otomatis via Cloud Build trigger dari GitHub repo ini.