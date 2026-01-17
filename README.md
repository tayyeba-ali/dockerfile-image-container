# Docker Containerization - Class 13 Assignment

This repository contains two simple containerized projects as per the assignment:

1. **Next.js Docker Project**
2. **FastAPI Docker Project**

---

## 1. Next.js Docker

### Project Folder
`nextjs-docker/`

### Docker Desktop - Images
![Next.js Docker Image]![docker nextjs](https://github.com/user-attachments/assets/3186d584-350a-4abe-87b2-2f0c0301c539)


### Docker Desktop - Running Container
![Next.js Running Container]<img width="1918" height="948" alt="fastapi docker" src="https://github.com/user-attachments/assets/5b6ac672-2674-4197-a7ce-0a2fd32fd632" />


### Run Locally
```bash
docker build -t nextjs-docker ./nextjs-docker
docker run -p 3000:3000 nextjs-docker
