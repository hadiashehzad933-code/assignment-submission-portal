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
```

## 1. Setup Instructions

Clone the repository:

```bash
git clone https://github.com/hadiashehzad933-code/assignment-submission-portal.git
cd assignment-submission-portal
```

Create virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 2. Run Application

```bash
python app.py
```

Open: http://localhost:5000

## 3. Run Tests

```bash
python -m pytest -v --import-mode=importlib tests/
```

Three automated tests are included:
- Valid submission is saved and displayed.
- Missing registration number is rejected.
- Invalid submission URL is rejected.

## 4. Docker Implementation

Build image:

```bash
docker build -t assignment-submission-portal:ci .
```

Create persistent volume:

```bash
docker volume create assignment-portal-data
```

Run container:

```bash
docker run -d --name assignment-portal-docker -p 5000:5000 -e DATA_DIR=/app/data -v assignment-portal-data:/app/data assignment-submission-portal:ci
```

The named volume preserves saved data after container recreation.

## 5. Docker Compose Implementation

Validate configuration:

```bash
docker compose --profile test config
```

Run tests:

```bash
docker compose --profile test run --name assignment-portal-compose-test test
```

Start portal:

```bash
docker compose up -d portal
```

Stop portal:

```bash
docker compose down
```

The external named volume preserves saved submissions.

## 6. Jenkins CI/CD Pipeline

Jenkins is configured using Pipeline Script from SCM.

GitHub Repository:

https://github.com/hadiashehzad933-code/assignment-submission-portal

Branch: main

Pipeline stages:

1. Build – Builds the Docker image.
2. Test with Docker – Runs tests inside Docker.
3. Test with Compose – Runs tests using the Compose test service.
4. Deploy – Deploys the portal only after both test stages pass.

Jenkins publishes JUnit XML test reports and archives them as build artifacts.

## 7. GitHub Webhook

A GitHub push webhook automatically triggers the Jenkins pipeline when changes are pushed to the main branch.

A tunnel provides external access to the local Jenkins controller.

## 8. Failure Testing

An intentional URL validation defect was introduced.

- Docker tests detected the defect.
- One test failed and two tests passed.
- Compose testing and deployment were skipped.
- The existing portal and saved data remained unchanged.
- After fixing the defect, all tests passed and Jenkins Build #20 completed successfully.

## 9. Conclusion

This project demonstrates containerisation, persistent storage, automated testing and CI/CD using Docker, Docker Compose, Jenkins and GitHub.