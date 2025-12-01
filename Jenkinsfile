pipeline {
    agent { label 'marks-slave' }   // our new agent label

    stages {
        stage('Checkout') {
            steps {
                // pull code from GitHub (configured in Jenkins job)
                checkout scm
            }
        }

        stage('Run in Docker Container') {
            steps {
                echo "Running marks_calc.py inside Docker container on marks-slave using docker CLI..."

                sh '''
                    docker run --rm \
                      -v "$PWD":/app \
                      -w /app \
                      python:3.12-slim \
                      python marks_calc.py
                '''
            }
        }
    }
}

