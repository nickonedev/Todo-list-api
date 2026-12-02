# Todo List API

A task-management REST API built with **NestJS, TypeScript, and MongoDB**. It includes user authentication, token refresh, and task listing with filtering and pagination.

## Features

- User registration and login
- JWT-based authentication with access and refresh tokens
- Create, retrieve, update, and delete tasks
- Filter tasks by title
- Paginate and sort task results
- Modular backend structure using NestJS

## Tech stack

- **Language:** TypeScript
- **Framework:** NestJS 10
- **Database:** MongoDB with Mongoose
- **Authentication:** Passport JWT and `@nestjs/jwt`
- **Validation:** class-validator
- **Security-related tooling:** NestJS throttler
- **Testing:** Jest and Supertest

## Getting started

### Prerequisites

- Node.js
- npm
- MongoDB connection string

### Installation

```bash
git clone https://github.com/nick-0037/Todo-list-api.git
cd Todo-list-api
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
DB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Use your own local values. Never commit real credentials or production secrets.

### Run in development

```bash
npm run start:dev
```

The API is configured to run locally at `http://localhost:3000`.

### Other useful scripts

| Command | Description |
| --- | --- |
| `npm run build` | Build the application |
| `npm start` | Start NestJS |
| `npm run start:dev` | Start with watch mode |
| `npm run start:prod` | Run the compiled application |
| `npm test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |

## API overview

### Authentication

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/auth/refresh-token` | Refresh an access token |

### Tasks

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/todo` | Create a task |
| GET | `/todo` | List tasks |
| PUT | `/todo/:id` | Update a task |
| DELETE | `/todo/:id` | Delete a task |

### List and filter tasks

The task listing endpoint supports pagination, sorting, and title filtering.

```http
GET /todo?page=1&limit=5&sortOrder=asc&title=meeting
```

| Parameter | Description |
| --- | --- |
| `page` | Page number (default: 1) |
| `limit` | Number of tasks per page (default: 10) |
| `sortOrder` | Sort direction: `asc` or `desc` |
| `title` | Optional title filter |

## Engineering focus

This project showcases backend concepts including authentication flows, modular API organization, MongoDB integration, request validation, pagination, and automated testing setup.

## Project reference

Built as a learning project inspired by the [roadmap.sh Todo List API challenge](https://roadmap.sh/projects/todo-list-api).
