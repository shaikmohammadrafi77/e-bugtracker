pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python Setup') {
            steps {
                sh '''
                    set -e
                    python3 -m venv .venv
                    .venv/bin/pip install --no-cache-dir -r Project/requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -e
                    .venv/bin/python -m py_compile Project/app.py
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -rf .venv Project/__pycache__ || true'
        }
    }
}
