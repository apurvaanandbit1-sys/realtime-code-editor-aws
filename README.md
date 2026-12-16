# Real-Time Collaborative Code Editor (Docker + AWS ECS)

A real-time collaborative code editor built with a React + Vite frontend and a Node.js + Express + Socket.IO + Yjs backend. Containerized with a multi-stage `dockerfile` and deployed on AWS ECS Fargate behind an Application Load Balancer.

## Deployment Flow

```mermaid
flowchart LR
    A[Local Code] --> B["Multi-stage Docker Build (linux/amd64)"]
    B --> C[Amazon ECR]
    C --> D[AWS ECS Fargate + ALB]
```

## What Was Set Up

- **Multi-stage `dockerfile`**: Builds the Vite frontend (`Frontend/dist`) in a `node:20-alpine` builder stage and copies the static output into `Backend/public` so Express serves both the app and WebSocket server from port `3000`.
- **Cross-platform image build**: Built for `linux/amd64` using `docker buildx` before pushing to Amazon ECR.
- **AWS Networking (`ap-northeast-1`)**: Configured a custom VPC, public subnets, and Security Groups for the Application Load Balancer and ECS tasks.
- **IAM & ECS Fargate**: Set up IAM task execution roles with scoped permissions and ran the container as an ECS Fargate service with `/health` check routing through the ALB.

> **Note:** The live AWS ALB and ECS service were spun down after testing to avoid ongoing cloud charges.

## Screenshots

![Live Multi-User Sync](./screenshots/live-sync.jpeg)

![AWS ECS Service Status](./screenshots/ecs-status.jpeg)

## Run Locally

### Option 1: Using Docker

```bash
docker build -f dockerfile -t collab-editor .
docker run -p 3000:3000 collab-editor
```

Then open `http://localhost:3000` in your browser.

### Option 2: Two-Terminal Dev Setup

Terminal 1 (Backend):
```bash
cd Backend
npm install
npm run dev
```

Terminal 2 (Frontend):
```bash
cd Frontend
npm install
npm run dev
```
