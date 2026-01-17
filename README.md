# Docker Containerization - Class 13 Assignment

This repository contains two simple containerized projects as per the assignment:

1. **Next.js Docker Project**
2. **FastAPI Docker Project**

---

## 1. Next.js Docker

### Project Folder
`nextjs-docker/`

### Docker Desktop - Images
![Next.js Docker Image](/images/docker%20nextjs.jpg)

### Docker Desktop - Running Container
![Next.js Running Container](/images/fastapi%20docker.png)

### Run Locally
```bash
docker build -t nextjs-docker ./nextjs-docker
docker run -p 3000:3000 nextjs-docker
