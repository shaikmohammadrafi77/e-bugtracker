```groovy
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

        stage('Deploy to EC2') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'bugtracker-ec2-ssh',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        set -eu

                        tar -czf bugtracker-release.tar.gz \
                            -C Project app.py requirements.txt templates

                        scp -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            bugtracker-release.tar.gz \
                            "$SSH_USER@10.0.1.13:/tmp/bugtracker-release.tar.gz"

                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@10.0.1.13" 'set -eu
                                APP_DIR=/home/ec2-user/e-bugtracker/Project
                                RELEASE_DIR=$(mktemp -d /tmp/bugtracker-release.XXXXXX)

                                tar -xzf /tmp/bugtracker-release.tar.gz -C "$RELEASE_DIR"

                                cp "$RELEASE_DIR/app.py" "$APP_DIR/app.py"
                                cp "$RELEASE_DIR/requirements.txt" "$APP_DIR/requirements.txt"
                                cp -a "$RELEASE_DIR/templates/." "$APP_DIR/templates/"

                                /home/ec2-user/e-bugtracker/Project/.venv/bin/pip install \
                                    -r "$APP_DIR/requirements.txt"

                                rm -rf "$RELEASE_DIR"
                                sudo systemctl restart bugtracker
                                sudo systemctl is-active --quiet bugtracker
                                curl -fsS http://127.0.0.1:5000/ >/dev/null

                                echo "Deployment successful"
                            '
                    '''
                }
            }
        }
    }
}
```
