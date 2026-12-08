# daily-diet

REST API to track daily meals, built with Fastify, TypeScript, Knex and Zod. Each user records meals, marks whether they were on the diet, and can check their progress through a metrics endpoint.

## Tech stack

- Node.js and TypeScript
- Fastify, with @fastify/cookie
- Knex with SQLite
- Zod for request validation and environment variable validation
- Vitest and Supertest for tests

## Features

- User registration identified by a session cookie (valid for 7 days).
- Create, list, read, update and soft delete meals.
- Each meal has a name, description, date (`YYYY-MM-DD`), hour (`HH:mm`) and an `isOnDiet` flag.
- Metrics per user: total meals, meals on the diet, meals out of the diet, best sequence of meals on the diet, and percentage of meals on the diet.
- A user can only read, update or delete their own meals.

## API endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | /users | Create a user and set the session cookie | Public |
| POST | /meals | Create a meal for the logged in user | Session cookie |
| GET | /meals | List the meals of the logged in user, newest first | Session cookie |
| GET | /meals/:id | Get one meal | Session cookie, owner only |
| PUT | /meals/:id | Update a meal | Session cookie, owner only |
| DELETE | /meals/:id | Soft delete a meal | Session cookie, owner only |
| GET | /meals/metrics | Get the meal metrics of the logged in user | Session cookie |

## Business rules

- Two users cannot register with the same email (returns 409).
- Requests to meal routes without a session cookie return 401.
- Accessing a meal that belongs to another user returns 403.
- Deleted meals are marked with a `deleted_at` timestamp and are not counted in the metrics.

## Entity relationship diagram

![DER](./DER.png)

## Getting started

Prerequisites: Node.js.

```bash
git clone https://github.com/bervalim/daily-diet.git
cd daily-diet
npm install
```

Create a `.env` file based on `.env.example`:

```
DATABASE_URL=./db/app.db
PORT=3333
```

Run the migrations and start the server:

```bash
npm run knex migrate:latest
npm run dev
```

The server listens on the port set in `PORT`, or 3333 by default.

## Tests

The tests use a separate database configured in `.env.test` (see `.env.test.example`).

```bash
npm test
```
