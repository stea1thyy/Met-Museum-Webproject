# Met Museum Project

This repository contains a museum collection browser with a Python API backend
and an Astro/React frontend.

## Project layout

```text
API_Backend_Server/       Flask API, requirements, and SQLite database
API_FrontEnd_Viewer/      Astro pages, React components, and website assets
SetUp - python book and setup code/
                          Notebook for creating/updating the database
```

The backend and frontend are separate applications. Start them in separate
terminals from this repository's directory.

### Backend

```powershell
cd API_Backend_Server
python -m pip install -r requirements.txt
python backend.py
```

API: <http://127.0.0.1:5000>
Database: `API_Backend_Server\instance\metmuseum.db`

### Frontend

```powershell
cd API_FrontEnd_Viewer
npm ci
npm run dev
```

Website: <http://127.0.0.1:4321>. Keep the backend running so the site can load
exhibition and artwork data. See the [frontend guide](./API_FrontEnd_Viewer/README.md)
for pages and build commands.

## Main API routes

- `GET /exhibitions` — list exhibitions
- `GET /exhibitions/<id>/artworks` — list artworks in an exhibition
- `GET /artworks/<id>` — artwork details
- `GET /artists` — list artists
- `GET /artists/<id>/artworks` — artworks by an artist
