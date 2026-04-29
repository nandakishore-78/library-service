# Library Service

A Flask-based microservice for managing a university library — book inventory, student borrowing, returns, and overdue fines. Part of a three-service microservices architecture built for the Software Engineering for Service Computing module at Leeds Beckett University.

The service provides both a REST API (used by the Student Portal) and a browser-based admin panel for managing stock and student accounts.

## Features

- Student registration via REST API (called by the Student Portal on account creation)
- Book borrowing and return tracking
- Automatic fine calculation for late returns
- Fine integration with the Finance Service — overdue fines are raised as invoices
- Admin panel for managing book inventory and viewing student records
- User-facing pages for browsing books, borrowing, and viewing transaction history

## Tech stack

- Python 3.x
- Flask
- MySQL
- Docker / Docker Compose
- Waitress (WSGI production server)
- Bootstrap / jQuery (frontend)

## Running with Docker Compose

```bash
docker-compose up
```

The service runs on port `80` by default.

## Running locally

1. Start a MySQL instance and run the schema:
   ```bash
   mysql -u root -p < migrations/mysql-migrations.sql
   ```
2. Create a `.env` file (see Configuration below)
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the server:
   ```bash
   python waitress-server.py
   ```

## Configuration

Create a `.env` file in the project root — this file is not committed:

```
DB_NAME=library
DB_APPLICATION_USER=<your_db_user>
DB_APPLICATION_PASSWORD=<your_db_password>
DB_ROOT_PASSWORD=<your_root_password>
```

## API endpoints

The following endpoints are called by the Student Portal:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/register` | Register a new student account in the library system |

Admin and user-facing routes are available through the browser UI at `/admin` and `/`.

## Running the tests

```bash
python -m pytest test/
```

Tests cover fine calculation logic, book availability checks, and helper utilities.

## Architecture

Part of a three-service microservices system:

```
Student Portal  ──►  Library Service  (this)
                ──►  Finance Service
Library Service ──►  Finance Service
```

When a student is created in the portal, the portal calls `/api/register` here to set up a library account. When a book is returned late, this service calculates the fine and sends a request to the Finance Service to create an invoice, which the student then pays through the finance payment portal.

## Module

Software Engineering for Service Computing — Leeds Beckett University
