# Docker Web Application – Containerization

## Project Overview
This project demonstrates Docker-based containerization
and deployment of an Nginx web application on AWS EC2.

## Technologies Used
- Docker
- Dockerfile
- Docker Hub
- AWS EC2
- Ubuntu Linux
- Nginx
- HTML

## Project Implementation
- Created a custom Dockerfile.
- Built Docker images.
- Created and managed Docker containers.
- Deployed an Nginx web application.
- Tagged Docker images.
- Pushed images to Docker Hub.
- Pulled images from Docker Hub.
- Verified application availability using HTTP 200 OK.

## Docker Hub
https://hub.docker.com/r/kamran2324/docker-web-application

## Run Application

Pull the image:

    docker pull kamran2324/docker-web-application:1.0

Run the container:

    docker run -d --name docker-web-container -p 80:80 kamran2324/docker-web-application:1.0

Access the application:

    http://YOUR-EC2-PUBLIC-IP

## Author
Kamran Bashir



## Project Screenshots

### 1. Building and Deploying
![Building and Deploying](screenshots/01-building-and-deploying.png)

### 2. About This Project
![About This Project](screenshots/02-about-this-project.png)

### 3. Tools and Technologies
![Tools and Technologies](screenshots/03-tools-and-technologies.png)

### 4. Project Architecture
![Project Architecture](screenshots/04-project-architecture.png)

### 5. What This Project Demonstrates
![What This Project Demonstrates](screenshots/05-what-this-project-demonstrates.png)

### 6. Learning by Building
![Learning by Building](screenshots/06-learning-by-building.png)
