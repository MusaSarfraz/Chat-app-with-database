# FastAPI Chat App with PostgreSQL

This project is a chat application built with **FastAPI** that supports real-time messaging over WebSockets. Messages are stored in a **PostgreSQL database** using SQLAlchemy. It comes with a simple HTML/JavaScript frontend for testing.

## Features

* Real-time chat with WebSockets
* PostgreSQL integration for message persistence
* Broadcasts join, leave, and chat messages to all connected clients
* Minimal HTML/JavaScript frontend included for quick testing

## Tech Stack

* **Backend:** FastAPI
* **Database:** PostgreSQL
* **ORM:** SQLAlchemy
* **Frontend:** Plain HTML + JavaScript

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/MusaSarfraz/Chat-app-with-database.git
cd Chat-app-with-database
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the database

Create an empty PostgreSQL database, then copy the environment template:

```bash
cp .env.example .env
```

Set `DATABASE_URL` in `.env` to your own connection string. `.env` is ignored by git, so your password stays on your machine. If the password contains special characters such as `@` or `/`, URL-encode them.

### 4. Run the application

```bash
uvicorn main:app --reload
```

### 5. Open in browser

Visit: [http://localhost:8000](http://localhost:8000)

Each new client is assigned a random ID. Messages are broadcast to all connected users and stored in the database.
