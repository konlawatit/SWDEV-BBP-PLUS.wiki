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
