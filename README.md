# Web Developer Test Submission

[![Watch the demo](https://res.cloudinary.com/dqzusd5rw/image/upload/v1774819406/d7eb0710-61fc-438e-9695-4891ce361a8f.png)](https://res.cloudinary.com/dqzusd5rw/video/upload/v1774819578/demo2_gtbyxn.webm)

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
