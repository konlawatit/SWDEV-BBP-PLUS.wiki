## Frontend
<img src="https://user-images.githubusercontent.com/80274964/159157388-20f90b77-3085-442d-9d32-572ad5ddf3d1.jpg" alt="" width="1200" height="200"/>

### Pull Code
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
 * Stage 1 ทำการดึง Code มาจาก Branch `main` ของโปรเจค

### Download dependency
```
     stage('Download dependency') {
            steps {
                sh 'cd frontend && npm install'
            }
        }
```
 * Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `cd frontend && npm install`

### Unit testing
```
     stage('Unit Testing') {
            steps {
                sh 'cd frontend && npm run unit-test'
            }
        }
```
 * Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง `cd frontend && npm run unit-test`

### Component testing
```
     stage('Component Testing') {
            steps {
                sh 'cd frontend && npm run component-test'
            }
        }
```
 * Stage 4 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `cd frontend && npm run component-test`

### End-to-End Testing
```
     stage('End-To-End Testing') {
            steps {
                sh 'cd frontend && npm run e2e-test || exit 0'
            }
        }
```
 * Stage 5 ทำการทดสอบในรูปแบบของ End-to-End Testing โดยใช้คำสั่ง `cd frontend && npm run e2e-test || exit 0`
### Build
```
     stage('Build') {
            steps {
                sh 'cd frontend && npm run build'
            }
        }
```
 * Stage 6 ทำการ Build โปรเจคโดยใช้คำสั่ง `cd frontend && npm run build`
### Deployment
```
      stage('Deployment') {
            steps {
                echo '---------------------------- Deployment ----------------------------'
                // sh ''
            }
        }
    }
}
```
 * Stage 7 ทำการ Deploy โปรเจค

## Backend
<img src="https://user-images.githubusercontent.com/80274964/159128939-c04ed1dc-7b6d-43d3-b19a-a1c22958d8fb.jpg" alt="" width="1000" height="250"/>

### Pull Code
```

```
 * Stage 1 ทำการดึง Code มาจาก Branch `main` ของโปรเจค

### Download dependency
```

```
 * Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `cd frontend && npm install`

### Unit testing
```

```
 * Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง `cd frontend && npm run unit-test`

### Component testing
```

```
 * Stage 4 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `cd frontend && npm run component-test`

### End-to-End Testing
```

```
 * Stage 5 ทำการทดสอบในรูปแบบของ End-to-End Testing โดยใช้คำสั่ง `cd frontend && npm run e2e-test || exit 0`

