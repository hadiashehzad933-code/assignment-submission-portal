
pipeline {
    agent {
        label 'fa23-bai-050-linux'
    }

    options {
        timestamps()
    }

    stages {

        stage('Build') {
            steps {
                sh '''
                    docker build -t assignment-submission-portal:ci .
                '''
            }
        }

        stage('Test with Docker') {
            steps {
                sh '''
                    mkdir -p reports

                    set +e

                    docker run \
                        --name assignment-portal-docker-test \
                        assignment-submission-portal:ci \
                        sh -c "mkdir -p /tmp/reports && python -m pytest -v --import-mode=importlib tests/ --junitxml=/tmp/reports/docker-junit.xml"

                    TEST_STATUS=$?

                    docker cp assignment-portal-docker-test:/tmp/reports/docker-junit.xml reports/docker-junit.xml

                    docker rm -f assignment-portal-docker-test

                    exit $TEST_STATUS
                '''
            }
        }

        stage('Test with Compose') {
            steps {
                sh '''
                    mkdir -p reports

                    set +e

                    docker compose --profile test run \
                        --name assignment-portal-compose-test \
                        test

                    TEST_STATUS=$?

                    docker cp assignment-portal-compose-test:/app/reports/compose-junit.xml reports/compose-junit.xml

                    docker rm -f assignment-portal-compose-test

                    exit $TEST_STATUS
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f assignment-portal-compose 2>/dev/null || true

                    docker compose up -d portal
                '''
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'reports/*-junit.xml',
                allowEmptyResults: true
            )

            archiveArtifacts(
                artifacts: 'reports/*.xml',
                allowEmptyArchive: true
            )
        }

        success {
            echo 'All tests passed. Portal deployed successfully.'
        }

        failure {
            echo 'Pipeline failed. Deployment was not performed if a test stage failed.'
        }
    }
}
