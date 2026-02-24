# 🎬 YouTube Static Clone – Dockerized Deployment

A simple static YouTube homepage clone built using **HTML, CSS**, and static assets.  
This project demonstrates containerization and cloud-ready deployment using Docker.

---

## 📌 Project Overview

This project is a static frontend clone of the YouTube homepage UI.  
It focuses on layout design and Docker-based deployment rather than backend functionality.

### 🎯 Objectives

- Practice containerization using Docker
- Serve static files using NGINX
- Understand Docker port mapping
- Push images to Docker Hub
- Deploy containerized apps across environments

---

## 🛠 Tech Stack

- HTML5  
- CSS3  
- NGINX (for serving static content)  
- Docker  

---

## 📁 Project Structure
```
youtube-clone-docker/
│
├── index.html
├── Elements/  # Basic webpage elements
├── Profile/
├── styles/
├── thumbnails/
│
├── Dockerfile
└── README.md
```

---

## 🐳 Docker Setup

### Dockerfile

```dockerfile
FROM nginx:alpine

# Remove default nginx content
RUN rm -rf /usr/share/nginx/html/*

# Copy project files to nginx serving directory
COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

### 🔎 What This Does

- Uses a lightweight NGINX Alpine image
- Copies static files into the NGINX serving directory
- Exposes port 80
- Runs NGINX in foreground mode

---

## 🌍 Deployment Ready

- Since this project is containerized, it can be deployed to:
- Any machine with Docker installed
- Cloud virtual machines (e.g., AWS EC2)
- Container-based hosting platforms

The application runs independently of the host OS, ensuring portability and consistency.

---

## 📚 Key Learnings

- Understanding Docker build context
- Writing a clean Dockerfile
- Port mapping between host and container
- Serving static content using NGINX
- Debugging common NGINX errors (403, missing index file)
- Image versioning and tagging
