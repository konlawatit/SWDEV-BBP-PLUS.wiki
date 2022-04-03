## Update Pipeline
### Frontend 
* [Design Pipeline Frontend](https://github.com/konlawatit/SWDEV-BBP-PLUS/wiki/Frontend-Design-pipeline--&-description)
### Backend 
* [Design Pipeline Backend](https://github.com/konlawatit/SWDEV-BBP-PLUS/wiki/Backend-Design-pipeline-&-description)
### Build and push Docker image
* Frontend 1.0 https://hub.docker.com/r/konlawatit/team-13-frontend
* Backend 1.0 https://hub.docker.com/r/konlawatit/team-13-backend

### [สรุปการสร้าง Dockerfile](https://github.com/konlawatit/SWDEV-BBP-PLUS/wiki/%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-dockerfile)




### สรุปเอกสารเรื่อง Best practices for writing Dockerfiles

### FrontEnd
```
FROM node:16.13.0-alpine
```
FROM ใช้ alpine image ซึ่งครอบคลุมการทำงานและมีขนาดเล็ก
```
WORKDIR /usr/app/frontend
# Install PM2 globally
# RUN yarn add pm2
```
ใช้ Path ที่ถูกเพื่อประกาศไดเร็กทอรีบน container docker
```
COPY ./package.json .

COPY yarn.lock .

```
คัดลอกแยกแต่ละรายการไม่นำมารวมกัน
```
RUN yarn install

COPY . .

RUN yarn run build
```
ใช้คำสั่ง RUN ที่อ่านง่าย เข้าใจ และสามารถปรับปรุงได้ง่ายขึ้น

COPY resource ฝั่ง frontend ไปยัง container 

COPY เฉพาะฝั่ง client
```
CMD ["npm", "start"]
```
ใช้ CMD ในรูปแบบของ array


### Backend
```
FROM node:16.13.0-alpine
```
```
WORKDIR /usr/app/backend
```
```
COPY ./package.json .
```
```
RUN yarn install
```
```
COPY . .
```
```
CMD ["yarn", "run", "start"]
```