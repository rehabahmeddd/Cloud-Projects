# example-frontend

This project is created to help learn docker configurations for frontend projects. The README starting from "Prerequisites" is written without Docker in mind so student has to figure out how to construct their configuration based on the README. However, there are some additional helpers added in the README and in the exercise description.

> Notice, that all the information is not needed in all the exercises. Don't just copy-paste.

# Prerequisites

Install [node](https://nodejs.org/en/download/). 

Example node install instructions for LTS node 16.x:
```
curl -sL https://deb.nodesource.com/setup_16.x | bash
sudo apt install -y nodejs
```

Check your install with `node -v && npm -v`

Install all packages with `npm install`

# Starting in production mode

## Exercise 1.12 -> to run the project

First, you need to build the static files with `npm run build`

This will generate them into `build` folder.

An example for serving static files:

Use npm package called serve to serve the project in port 5001:
- install: `npm install -g serve`
- serve: `serve -s -l 5001 build`

Test that the project is running by going to <http://localhost:5001>

## Exercise 1.14 -> to connect to backend

By default, the expected path to backend is /api. This is where the application will send requests. 
To manually configure API path, build with `REACT_APP_BACKEND_URL` environment value set, for example `REACT_APP_BACKEND_URL=http://example.com npm run build`

# Running the Frontend with Docker

## Build the Docker Image

Navigate to the `example-frontend` directory and build the Docker image:

```
docker build \
--build-arg REACT_APP_BACKEND_URL=http://localhost:8080 \
-t example-frontend .
```

* `REACT_APP_BACKEND_URL` specifies the backend API URL.
* Replace `http://localhost:8080` with your backend address if different.

## Run the Docker Container

Run the container and expose port **5001**:

`docker run -p 5001:5001 example-frontend`

This maps:`Host port 5001 → Container port 5001`

## Access the Application

Open your browser and go to:`http://localhost:5001`

The frontend will now be running inside a Docker container and will send API requests to the configured backend URL.


