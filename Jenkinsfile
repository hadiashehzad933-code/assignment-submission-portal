
pipeline {
    agent {
        label 'fa23-bai-050-linux'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh 'python3 --version'
                sh 'python3 -m pip --version'
                sh 'echo "Job Name: $JOB_NAME"'
                sh 'echo "Build Number: $BUILD_NUMBER"'
                sh 'echo "Agent Name: $NODE_NAME"'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'mkdir -p reports'
                sh 'python3 -m pytest -v --import-mode=importlib tests/ --junitxml=reports/junit.xml'
            }
        }

        stage('Generate Report') {
            steps {
                sh 'python3 generate_report.py'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'test-report.json, reports/junit.xml',
                                 allowEmptyArchive: true
            }
        }

        stage('Send Report') {
            steps {
                sh 'curl -X POST -H "Content-Type: application/json" --data-binary "@test-report.json" http://host.docker.internal:5001/report'
            }
        }
    }
}
