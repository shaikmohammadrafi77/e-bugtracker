
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        APP_DIR = '/opt/bugtracker'
        SERVICE_NAME = 'bugtracker'
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Check Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Create Virtual Environment') {
            steps {
                dir('Project') {
                    sh 'rm -rf .venv && python3 -m venv .venv'
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('Project') {
                    sh '.venv/bin/pip install -r requirements.txt'
                }
            }
        }

        stage('Validate Application') {
            steps {
                dir('Project') {
                    sh '.venv/bin/python -m py_compile app.py'
                    sh '.venv/bin/python -c "import app; print(\'Application import successful\')"'
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    set -eu

                    echo "Preparing application directory..."

                    mkdir -p "$APP_DIR/templates"

                    echo "Copying application files..."

                    cp Project/app.py "$APP_DIR/"
                    cp Project/requirements.txt "$APP_DIR/"
                    cp -a Project/templates/. "$APP_DIR/templates/"

                    echo "Installing production dependencies..."

                    "$APP_DIR/.venv/bin/pip" install \
                        -r "$APP_DIR/requirements.txt"

                    echo "Restarting application service..."

                    sudo /usr/bin/systemctl restart "$SERVICE_NAME"

                    SERVICE_STATUS=$(sudo /usr/bin/systemctl is-active "$SERVICE_NAME")

                    test "$SERVICE_STATUS" = "active"

                    echo "Deployment successful"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    set -eu

                    echo "Checking application health..."

                    for i in $(seq 1 12); do
                        if curl -fsS http://127.0.0.1:5000/ >/dev/null; then
                            echo "HTTP health check successful"
                            exit 0
                        fi

                        sleep 5
                    done

                    echo "Application health check failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }







        
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
