# Dockerized Web Application

## Description
A simple static web application containerized using Docker and deployed using Nginx.

## Technologies
- Docker
- Nginx
- HTML

## Build Image
docker build -t dockerized-web-app .

## Run Container
docker run -d -p 8080:80 dockerized-web-app

## Access Application
http://localhost:8080