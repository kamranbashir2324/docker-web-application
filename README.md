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
