
pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'git@github.com:shaikmohammadrafi77/e-bugtracker.git'
            }
        }

        stage('Check Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('Project') {
                    sh 'python3 -m venv .venv'
                    sh '.venv/bin/pip install -r requirements.txt'
                }
            }
        }

        stage('Validate Application') {
            steps {
                dir('Project') {
                    sh '.venv/bin/python -m py_compile app.py'
                }
            }
        }

        stage('Run Automated Tests') {
            steps {
                dir('Project') {
                    sh '.venv/bin/python -m pip install unittest-xml-reporting'
                    sh '.venv/bin/python -m xmlrunner discover -s . -p "test_app.py" -o test-reports'
                }
            }
            post {
                always {
                    junit 'Project/test-reports/*.xml'
                }
            }
        }
    }
}
