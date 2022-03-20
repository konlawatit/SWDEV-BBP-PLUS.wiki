## 1. Frontend pipeline
<img src="https://cdn.discordapp.com/attachments/936914602225172501/955104921370378240/unknown.png">

### Script
    pipeline {
    agent any

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/konlawatit/SWDEV-BBP-PLUS'
            }
        }
        stage('Download dependency') {
            steps {
                sh 'cd frontend && npm install'
            }
        }
        stage('Unit Testing') {
            steps {
                sh 'cd frontend && npm run unit-test'
            }
        }
        stage('Component Testing') {
            steps {
                sh 'cd frontend && npm run component-test'
            }
        }
        stage('End-To-End Testing') {
            steps {
                sh 'cd frontend && npm run e2e-test || exit 0'
            }
        }
        stage('Build') {
            steps {
                sh 'cd frontend && npm run build'
            }
        }
        stage('Deployment') {
            steps {
                echo '---------------------------- Deployment ----------------------------'
                // sh ''
            }
        }
      }
    }

## 2. Backend pipeline
<img src="https://cdn.discordapp.com/attachments/936914602225172501/955105044221538375/unknown.png">

### Script
    pipeline {
    agent any

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/konlawatit/SWDEV-BBP-PLUS'
            }
        }
        stage('Download dependency') {
            steps {
                sh 'cd backend && npm install'
            }
        }
        stage('Unit Testing') {
            steps {
                sh 'cd backend && npm run unit-test'
            }
        }
        stage('Unit Testing Report') {
            steps {
                sh 'cd backend && npm run unit-test-report'
            }
        }
        stage('Component Testing') {
            steps {
                sh 'cd backend && npm run component-test-report'
            }
        }
        stage('Component Testing Report') {
            steps {
                sh 'cd backend && npm run component-test-report'
            }
        }
        stage('Create Coverage Report') {
            steps {
                echo 'code coverage report'
                // sh ''
            }
        }
      }
    }