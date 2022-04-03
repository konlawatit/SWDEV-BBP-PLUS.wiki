### สรุปการสร้าง Dockerfile
## Frontend
  1. 
```
FROM node:16.13.0-alpine
```
  2. 
```
WORKDIR /usr/app/frontend
```
  3. 
```
COPY ./package.json .
```
  4. 
```
COPY yarn.lock .
```
  5. 
```
RUN yarn install
```
  6. 
```
COPY . .
```
  7. 
```
RUN yarn run build
```
  8. 
```
CMD ["npm", "start"]
```

## Backend
  1. 
```
FROM node:16.13.0-alpine
```
  2. 
```
WORKDIR /usr/app/backend
```
  3. 
```
COPY ./package.json .
```
  4. 
```
RUN yarn install
```
  5. 
```
COPY . .
```
  6. 
```
CMD ["yarn", "run", "start"]
```



