Demo Project
Dockerize Node.js application
Technologies used:
Docker, Node.js
Project Description:
Write Dockerfile to build a Node.js application.

## install node
```bash
FROM node:20-alpine
```

## create /home/app folder
```bash
RUN mkdir -p /home/app
```

## copy files in app folder to /home/app
```bash
COPY ./app /home/app
```

## set default directory so that next commands executes in /home/app 
```bash
WORKDIR /home/app
```

## install package
```bash
RUN npm install
```

## start the app with "node server.js"
```bash
node server.js
```
