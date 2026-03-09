# Containerized Flask Notes App with Firestore

This project contains two versions of a Flask-based notes application that uses Google Cloud Firestore as a backend.

## Prerequisites

1.  **Google Cloud Project:** You need a project with Firestore enabled.
2.  **Service Account:** Create a service account with "Cloud Datastore User" or "Firebase Firestore Admin" permissions.
3.  **Service Account Key:** Download the JSON key file and save it as `service-account.json` in the root of this project.

## Structure

- `flask-firestore-notes/`: Version 1 - Simple CRUD.
- `flask-firestore-notes-v2/`: Version 2 - CRUD with search feature and updated UI.
- `docker-compose.yml`: Easily run both versions locally for comparison.
- `build_images.sh`: Script to build Docker images for both versions.

## Running the Application

### Using Docker Compose

1.  Place your `service-account.json` in the root directory.
2.  Run:
    ```bash
    docker-compose up -d
    ```
3.  Version 1 will be available at: http://localhost:5001
4.  Version 2 will be available at: http://localhost:5002

### Building Images Individually

To build the images:
```bash
./build_images.sh
```

To run an image manually:
```bash
docker run -p 8080:8080 
  -v $(pwd)/service-account.json:/app/service-account.json 
  -e GOOGLE_APPLICATION_CREDENTIALS=/app/service-account.json 
  notes-app:v1
```

## Firestore Setup

- Data is stored in a collection named `notes`.
- Each document has `content` (string) and `created_at` (timestamp) fields.
# my-flask-repo
# my-flask-repo
# my-flask-repo
# my-flask-repo
