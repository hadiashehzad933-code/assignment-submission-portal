# Assignment Submission Portal – DevOps Lab Final

A containerised Assignment Submission Portal developed using Flask, Docker, Docker Compose, Jenkins and GitHub.

## Features

- Student assignment submission through a web interface.
- Validation of required fields and submission URLs.
- SQLite database for storing submissions.
- Environment-based data directory and application port.
- Persistent storage using Docker named volumes.
- Automated testing using Pytest.
- CI/CD pipeline using Jenkins and GitHub webhook.

## Technologies Used

- Python and Flask
- SQLite
- Pytest
- Docker
- Docker Compose
- Jenkins
- Git and GitHub

## Project Structure

```text
Assignment-Submission-Portal/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── compose.yaml
├── Jenkinsfile
├── README.md
├── tests/
│   └── test_app.py
└── reports/