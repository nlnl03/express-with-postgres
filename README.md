# Restaurants REST API – Express + PostgreSQL

A RESTful API for managing restaurants, built with **Node.js, Express and PostgreSQL** (`node-postgres`). The project practises connecting Express to a relational database with a connection pool and **parameterised SQL queries**.

> **Status:** learning project. List, get-by-ID and create are connected to PostgreSQL; update and delete currently return placeholder responses.

## API

Base URL: `/api/v1/restaurants`

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| GET    | `/`      | List all restaurants (with a result count) | Implemented |
| GET    | `/:id`   | Get a restaurant by ID | Implemented |
| POST   | `/`      | Create a restaurant (`name`, `location`, `price_range`) | Implemented |
| PUT    | `/:id`   | Update a restaurant | Placeholder |
| DELETE | `/:id`   | Delete a restaurant | Placeholder |

Responses follow a consistent JSON envelope:

```json
{
  "status": "success",
  "results": 2,
  "data": { "restaurants": [ ... ] }
}
```

## Tech Stack

- Node.js, Express 4
- PostgreSQL with `pg` (connection `Pool`)
- dotenv, nodemon

## Project Structure

```
express-with-postgres/
└── server/
    ├── server.js      # Express app and routes
    └── db/index.js    # PostgreSQL pool and query helper
```

## Getting Started

### 1. Database

```sql
CREATE TABLE restaurants (
  id          BIGSERIAL PRIMARY KEY,
  name        VARCHAR(50) NOT NULL,
  location    VARCHAR(50) NOT NULL,
  price_range INT NOT NULL CHECK (price_range BETWEEN 1 AND 5)
);
```

### 2. Server

```bash
cd server
npm install
npm install dotenv
```

Create `server/.env` (read automatically by `pg`):

```env
PORT=3000
PGUSER=<user>
PGPASSWORD=<password>
PGHOST=localhost
PGPORT=5432
PGDATABASE=<database>
```

Run it:

```bash
npx nodemon server.js
```

Example request:

```bash
curl -X POST http://localhost:3000/api/v1/restaurants \
  -H "Content-Type: application/json" \
  -d '{"name": "Pizza Place", "location": "Tel Aviv", "price_range": 2}'
```

## Author

**Noam Lavi** · [GitHub](https://github.com/nlnl03)
