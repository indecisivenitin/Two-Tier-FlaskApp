# 🚀 Two-Tier Flask App (Dockerized)

A simple two-tier web application that allows users to submit input through a Flask web interface and store it in a MySQL database.

This project demonstrates containerization using Docker and orchestration using Docker Compose (v2).

---

## 🏗️ Architecture

Flask (App Tier)  →  MySQL (Database Tier)

- The Flask application handles user input.
- The MySQL database stores the submitted data.
- Both services communicate through Docker networking.

---

## 🛠️ Tech Stack

- Python (Flask)
- MySQL
- Docker
- Docker Compose v2

---

## 🐳 Docker Hub Image

Docker Image available at:

https://hub.docker.com/r/nitinondevops/two-tier-flask-app

You can pull it using:

```bash
nitinondevops/two-tier-flask-app-flask
