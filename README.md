# Flask Docker Application with Prometheus and Grafana Monitoring

## Project Overview

This project demonstrates how to containerize a Python Flask application using Docker and monitor Docker containers using Prometheus, cAdvisor and Grafana.

Docker Compose is used to build and run the application and monitoring services together.

## Architecture

          Flask Application
             Port 5000
                 |
             Docker
                 |
              cAdvisor Port 8081
                 |
             Prometheus Port 9090
                 |
              Grafana
             Port 3000

## Technologies Used

- Python and Flask
- Docker
- Docker Compose
- Prometheus
- cAdvisor
- Grafana

## Features

- Containerized Flask web application.
- Automated image build using Docker Compose.
- Multiple services managed through Docker Compose.
- Container metrics collected using cAdvisor.
- Prometheus used for metrics collection.
- Grafana used for metrics visualization.
- Monitoring of CPU, memory and network usage.

## Project Setup

Clone the repository:
git clone https://github.com/NARESH838/docker-prometheus-grafana.git

Move into the project directory:
ls
cd docker1-web

Build and start the containers:
docker compose up -d --build

Check running containers:
docker compose ps

## Access Services

| Service | URL |
|---|---|
| Flask | http://localhost:5000 |
| cAdvisor | http://localhost:8081 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

## Monitoring

Prometheus collects container metrics from cAdvisor.

Grafana uses Prometheus as its data source to visualize container metrics.

## Stop the Containers

docker compose down

## Learning Outcomes

- Understanding Docker image building and containers.
- Managing multiple services with Docker Compose.
- Understanding Prometheus metrics collection.
- Monitoring Docker containers using cAdvisor.
- Creating monitoring dashboards using Grafana.


Naresh
