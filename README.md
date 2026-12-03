# FastAPI & Pydantic Course Notebook

An interactive, browser-based course notebook for learning how to build a student management API with FastAPI and Pydantic. The course progresses from a first endpoint to PostgreSQL, Docker, and deployment on Render.

The entire notebook is contained in `index.html`. It has no build step or external JavaScript dependencies.

## Features

- 10 guided chapters across four course stages
- Checklists and quizzes with XP rewards
- Chapter badges and level progression
- A course roadmap and endpoint map
- A built-in API playground that simulates the JSON-based API
- Practice missions for successful, invalid, and missing requests
- Light and dark themes
- Progress saved in browser `localStorage`
- A PostgreSQL/FastAPI connection walkthrough in Chapter 7
- Responsive layouts for desktop and mobile

## Course Content

1. Introduction and setup
2. HTTP basics and loading JSON
3. Path parameters
4. Query parameters
5. Pydantic fundamentals
6. Request bodies and CRUD with JSON
7. PostgreSQL and SQLAlchemy
8. Dockerization
9. Deployment
10. Recap and next steps

The four stages are:

- FastAPI basics on JSON
- Pydantic and CRUD
- Database
- Docker and deployment

## API Playground

The playground provides a pretend version of the JSON API completed in Chapter 6. It does not start a FastAPI server or modify a real database.

It supports:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/students` | List all students |
| `GET` | `/students/{student_id}` | Get one student |
| `GET` | `/students?course=Python` | Filter by course |
| `GET` | `/sort?sort_by=marks&order=desc` | Sort by marks or age |
| `POST` | `/students` | Create a student |
| `PUT` | `/students/{student_id}` | Update one or more fields |
| `DELETE` | `/students/{student_id}` | Delete a student |

Ready-made presets include successful requests, missing students, filtering, sorting, validation failures, updates, and deletion.

The playground starts with five sample students and can be reset to the original dataset.

## Run the Notebook

Open `index.html` directly in a browser:

```bash
xdg-open index.html
```

Or serve the project locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Progress and Storage

Progress is stored in the browser under the local storage key `fastapi-quest-v1`. It includes:

- Completed checklist items
- Quiz answers and first-answer results
- Completed chapters
- Earned badges
- Completed playground missions
- XP and level state

Use **Reset my progress** on the Roadmap to clear the saved course state.

## Project Structure

```text
.
├── index.html  # Notebook, styles, content, state, and playground
└── README.md
```

## Learning Path

By the end of the course, the project moves through:

- FastAPI and Uvicorn
- HTTP methods and status codes
- Path and query parameters
- Pydantic models and validation
- JSON-backed CRUD endpoints
- PostgreSQL and SQLAlchemy
- Docker and Docker Compose
- Environment variables
- Deployment with Render