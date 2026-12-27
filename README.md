# Node.js App with Docker and Jenkins

A small Express app that returns a greeting on `/`. The app is packaged with Docker, and a Jenkins pipeline builds the image and starts the container.

## Tech stack

- Node.js 20 and Express 4
- Docker
- Jenkins

## Project structure

```text
node-js/
├── app.js            Express server on port 5000
├── package.json
├── package-lock.json
├── Dockerfile        Node 20 image; installs packages and starts the app
├── Jenkinsfile       Builds the image and runs the container
├── deploy.sh         Local script: build the image and run the container
└── .gitignore
```

## Run locally

```bash
npm install
npm start
```

Open <http://localhost:5000>. The page shows `Hello from Dockerized NodeJS app!`.

## Run with Docker

```bash
docker build -t nodejs-docker-jenkins .
docker run -d -p 5000:5000 --name nodejs-docker-jenkins nodejs-docker-jenkins
```

Or run `./deploy.sh`, which rebuilds the image and replaces the old container.

## Jenkins pipeline

The `Jenkinsfile` has two stages: build the Docker image `node-app` and run it on port 5000.
