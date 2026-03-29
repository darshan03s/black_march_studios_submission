# Web Developer Test Submission

[![Watch the demo](https://res.cloudinary.com/dqzusd5rw/image/upload/v1774811648/4b504b86-c6c2-44b6-a03e-536cd2d3f929.png)](https://res.cloudinary.com/dqzusd5rw/video/upload/v1774811547/demo_kmtfqn.webm)

---

### Tasks Completed

- Set up Teable using Docker (with Postgres + Redis)
- Successfully ran the application locally
- Modified the email change flow to remove SMTP verification requirement
- Users can now change their email directly without confirmation

---

## Project Structure

```
/
├── README.md              # This file
├── demo.webm              # Demo video
└── teable-1.8.0/          # Original project (modified)
```

---

## Setup Instructions

### 1. Navigate to project

```bash
cd teable-1.8.0
```

---

### 2. Build Docker image

```bash
docker build -f dockers/teable/Dockerfile -t teable:local .
```

---

### 3. Start services

```bash
cd dockers/examples/standalone
```

```bash
docker compose up -d
```

---

### 4. Access application

http://localhost:3000

Create an account and use the app.

---

## Source

Base repository: https://github.com/teableio/teable (v1.8.0)
