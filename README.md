# Project 7: Containerizing Apps with Docker

## Objective

This lab demonstrates how to containerize a web application using Docker by building custom images with Flask and Nginx, then publishing those images to a container registry such as Docker Hub or Amazon Elastic Container Registry (ECR).

The project reflects real-world DevOps workflows for packaging, distributing, and running applications consistently across development and production environments.

---

## Architecture / Environment Overview

The environment consists of:

- Dockerfile defining application and web server configuration  
- Flask application serving backend logic  
- Nginx reverse proxy handling HTTP requests  
- Container registry (Docker Hub or AWS ECR) for image storage  
- Docker runtime for building and running containers  

### Container Workflow

Dockerfile → Build → Registry → Run


### Core Components

- **Dockerfile:** Blueprint for building container images  
- **Flask App:** Lightweight Python web application  
- **Nginx:** Front-facing web server and reverse proxy  
- **Container Registry:** Stores versioned images  
- **Docker Engine:** Executes containers  

---

## Prerequisites

- Docker installed locally or on cloud VM  
- Docker Hub or AWS ECR account  
- Basic understanding of:
  - Containers and images  
  - Linux command line  
  - Web application fundamentals  
- Python installed (for Flask app development)  

---

## Steps Performed

1. Created Flask web application  
2. Wrote Dockerfile for application container  
3. Configured Nginx reverse proxy  
4. Built Docker images locally  
5. Tested containers locally  
6. Tagged images for registry  
7. Pushed images to Docker Hub or ECR  
8. Pulled and ran images from registry  

---

## Validation & Verification

The container workflow was verified by:

- Successful image builds without errors  
- Application running inside container  
- Nginx properly proxying requests to Flask app  
- Images accessible in container registry  
- Containers launched from registry images  

### Key Observations

- Containers ensured consistent runtime environments  
- Registry simplified distribution and versioning  
- Nginx improved request handling and scalability  

---

## Security & Operational Considerations

- Minimal base images to reduce attack surface  
- Environment variables for secrets management  
- Non-root container execution where applicable  
- Image version tagging for rollback  

### Operational Trade-offs

- Container networking complexity  
- Registry authentication overhead  
- Need for image vulnerability scanning  

---

## Lessons Learned

- Docker simplifies application portability  
- Layered images improve build efficiency  
- Registries enable scalable deployments  
- Reverse proxies enhance containerized apps  

### Future Improvements

- Add Docker Compose for multi-container orchestration  
- Implement CI/CD image pipelines  
- Add container security scanning  
- Migrate workloads to Kubernetes or ECS  

---

## Project Summary

Built and containerized a Flask application with Nginx using Docker, then published images to a container registry to demonstrate full container build, distribution, and runtime workflows.

This project demonstrates modern DevOps containerization practices used in production systems.

