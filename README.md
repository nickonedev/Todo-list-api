# Todo List API

> A task-management REST API with secure authentication, refresh-token rotation, rate limiting, per-user data isolation, filtering and pagination.

![NestJS](https://img.shields.io/badge/NestJS_10-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

## Overview

The backend for a to-do application. Users sign up, log in and manage their own tasks. The focus is on authentication done properly: short-lived access tokens, long-lived refresh tokens that are rotated on every use and stored only as hashes, and global rate limiting against brute-force attempts.

## Authentication flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as MongoDB
    C->>A: POST /auth/login
    A->>DB: Verify bcrypt password
    A->>DB: Store bcrypt hash of the refresh token
    A-->>C: accessToken (1h) + refreshToken (7d)
    C->>A: GET /todo (Bearer accessToken)
    A-->>C: Only this user's tasks
    C->>A: POST /auth/refresh-token
    A->>DB: Compare with stored hash
    A-->>C: New accessToken + new refreshToken (rotation)
```

## Features

- **Access and refresh tokens**: access tokens expire after 1 hour; refresh tokens last 7 days.
- **Refresh-token rotation**: every refresh issues a new pair and invalidates the previous token.
- **Hashed secrets**: passwords and refresh tokens are stored as bcrypt hashes, never in plain text.
- **Rate limiting**: a global NestJS throttler allows 10 requests per 20 seconds per client.
- **Per-user isolation**: every task query is scoped to the user ID in the token; other users' tasks return `404`.
- **Task CRUD** with **pagination**, **sorting** and **case-insensitive title search**.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | NestJS 10 |
| Language | TypeScript |
| Database | MongoDB, Mongoose |
| Auth | Passport JWT, `@nestjs/jwt`, bcryptjs |
| Security | `@nestjs/throttler` |
| Testing | Jest, Supertest |

## API endpoints

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Get an access token and a refresh token |
| POST | `/auth/refresh-token` | Exchange a refresh token for a new pair |

### Tasks (require `Authorization: Bearer <accessToken>`)

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/todo` | Create a task |
| GET | `/todo` | List tasks |
| PUT | `/todo/:id` | Update a task |
| DELETE | `/todo/:id` | Delete a task |

### Listing, filtering and pagination

```http
GET /todo?page=1&limit=5&sortOrder=asc&title=meeting
```

| Parameter | Default | Description |
| --- | --- | --- |
| `page` | `1` | Page number |
| `limit` | `10` | Tasks per page |
| `sortOrder` | `desc` | `asc` or `desc` by creation date |
| `title` | | Case-insensitive search in the title |

Example response:

```json
{
  "data": [{ "id": 1, "title": "Team meeting", "description": "Prepare the agenda" }],
  "page": 1,
  "limit": 5,
  "total": 1
}
```

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB connection string (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/nickonedev/Todo-list-api.git
cd Todo-list-api
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
DB_URI=mongodb://localhost:27017/todo
JWT_SECRET=change-me
```

### Run

```bash
npm run start:dev
```

The API runs on `http://localhost:3000`.

### Scripts

| Command | Description |
| --- | --- |
| `npm run start:dev` | Start in watch mode |
| `npm run build` | Compile the project |
| `npm run start:prod` | Run the compiled build |
| `npm test` | Run the unit tests |

## Author

**Nick Sanchez**, Backend Developer
[GitHub](https://github.com/nickonedev) · [LinkedIn](https://www.linkedin.com/in/nick-sanchez-277990314/)
