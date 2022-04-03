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




Exclude with .dockerignore
To exclude files not relevant to the build (without restructuring your source repository) use a .dockerignore file. This file supports exclusion patterns similar to .gitignore files. For information on creating one, see the .dockerignore file.

Don’t install unnecessary packages
To reduce complexity, dependencies, file sizes, and build times, avoid installing extra or unnecessary packages just because they might be “nice to have.” For example, you don’t need to include a text editor in a database image.

Dockerfile instructions
These recommendations are designed to help you create an efficient and maintainable Dockerfile.
FROM
Dockerfile reference for the FROM instruction
Whenever possible, use current official images as the basis for your images. We recommend the Alpine image as it is tightly controlled and small in size (currently under 6 MB), while still being a full Linux distribution.

ENV
Dockerfile reference for the ENV instruction

To make new software easier to run, you can use ENV to update the PATH environment variable for the software your container installs. For example, ENV PATH=/usr/local/nginx/bin:$PATH ensures that CMD ["nginx"] just works.

The ENV instruction is also useful for providing required environment variables specific to services you wish to containerize, such as Postgres’s PGDATA.

Lastly, ENV can also be used to set commonly used version numbers so that version bumps are easier to maintain, as seen in the following example:
Similar to having constant variables in a program (as opposed to hard-coding values), this approach lets you change a single ENV instruction to auto-magically bump the version of the software in your container.

Each ENV line creates a new intermediate layer, just like RUN commands. This means that even if you unset the environment variable in a future layer, it still persists in this layer and its value can be dumped. You can test this by creating a Dockerfile like the following, and then building it.