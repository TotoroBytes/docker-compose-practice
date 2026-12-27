# Exercise 2.11 – Your Development Environment

## Project

For this exercise, I used my existing Flask Task Manager application, which uses Python, Flask and SQLite.

I created a separate Docker Compose configuration (`docker-compose.dev.yaml`) for the development environment.

## Development Environment

The application runs inside a Docker container using Python 3.12 and Flask.

The development environment uses a bind mount to synchronize the project directory on the host machine with `/app` inside the container.

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/app
```

This allows changes made to the source code on the host machine to become immediately available inside the container.

Flask debug mode is enabled, allowing the development server to automatically reload when source files change.

## Database Persistence

The application uses SQLite to store tasks in `tasks.db`.

Since the project directory is bind-mounted to `/app`, the database file is stored in the host project directory. This ensures that database data survives container removal and recreation.

## Testing

I tested the development environment by:

1. Starting the application using Docker Compose.
2. Accessing the application at `http://localhost:5000`.
3. Modifying `app.py` and verifying that Flask automatically reloaded the application.
4. Adding a new task through the web interface.
5. Stopping and removing the container using `docker compose down`.
6. Recreating the container and verifying that the previously added task was still present.

All tests were successful.

## Commands

Start the development environment:

```bash
docker compose -f docker-compose.dev.yaml up --build -d
```

Stop and remove the container:

```bash
docker compose -f docker-compose.dev.yaml down
```
