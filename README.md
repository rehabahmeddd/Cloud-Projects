# Docker Containerization - Mini Project 1

## Overview
This project involves containerizing a full-stack application to create a consistent development and deployment experience. The setup includes a frontend, a backend, a Redis cache, a Postgres database, and an Nginx reverse proxy.

## 📺 Project Demo (YouTube)

[![Project Demo](https://img.youtube.com/vi/JhElAl5m0Rc/0.jpg)](https://youtu.be/JhElAl5m0Rc)

---

## 🚀 Getting Started

### Prerequisites
* Docker and Docker Compose installed.
* Project source code cloned from the [official repository](https://github.com/docker-hy/material-applications/tree/main).

### Installation & Setup
1. Clone this repository to your local machine.
2. Ensure your `.env` file is present in the root directory for backend and database configurations.
3. Build and start all services using Docker Compose:
   ```bash
   docker compose up --build

   ```
4. Access the application at: [http://localhost](http://localhost)

---

## 🏗️ Services Architecture

### 1. Frontend & Backend
- **Frontend**
  - Runs in a container with port `5001` exposed internally.
  - Served to users through Nginx on port `80`.
- **Backend**
  - Runs in a container on port `8080`.
  - Handles API requests from the frontend.
- **Security**
  - Both services run as non-root users for improved container security.
  - The backend uses Alpine Linux and creates its application user with `adduser`.

### 2. Infrastructure & Routing
- **Redis**
  - Used as a key-value cache for the backend endpoint: `/ping?redis=true`
- **Postgres**
  - Stores application messages.
- **Nginx (Reverse Proxy)**
  - Acts as the main entry point at `http://localhost`
  - Requests to `/api/` are forwarded to the backend container.
  - All other requests are forwarded to the frontend container.

---

## 💾 Data Persistence
Database persistence is implemented with a manual bind mount in `docker-compose.yaml`.

- **Location**
  - Data is stored locally in the `./database` directory.

- **Verification**
  1. Save messages through the frontend.
  2. Run:
  ```bash
  docker compose down
  docker compose up
  ```
  3. Verify that the messages are still present.

- **Reset**
  - Deleting the `./database` folder removes persisted database data.

---

## 📝 Documented Assumptions
- **Port Conflict**
  - The frontend internal port was changed to `5001` to avoid conflicts in the local environment.
  - The redis host port was also changed to `6890` instead as redis job is working on `6879`.
- **Service Readiness**
  - `restart: unless-stopped` is applied to the backend so it retries while Redis and Postgres are still initializing.

---

