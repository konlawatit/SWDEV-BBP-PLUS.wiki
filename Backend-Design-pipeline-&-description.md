## Backend
<img src="https://user-images.githubusercontent.com/80274964/159128939-c04ed1dc-7b6d-43d3-b19a-a1c22958d8fb.jpg" alt="" width="1000" height="250"/>

[Team 13 Jenkins Backend](http://128.199.188.21:8080/job/team-13-backend/)

### Pull Code
```
stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/konlawatit/SWDEV-BBP-PLUS'
            }
        }
```

 * Stage 1 ทำการดึง Code มาจาก Branch `main` ของโปรเจค

### Download dependency
```
pipeline {
    agent any

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/konlawatit/SWDEV-BBP-PLUS'
            }
        }
```
 * Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `cd frontend && npm install`

### Unit testing
```
stage('Unit Testing') {
            steps {
                sh 'cd backend && npm run unit-test'
            }
        }
```
 * Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง `cd frontend && npm run unit-test`

### Component testing
```
stage('Component Testing') {
            steps {
                sh 'cd backend && npm run component-test'
            }
        }
```
 * Stage 4 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `cd frontend && npm run component-test`

### Deployment
```
stage('Deployment') {
            steps {
                echo '---------------------------- Deployment ----------------------------'
                // sh ''
            }
        }
```
 * Stage 5 ทำการ Deploy โปรเจค
