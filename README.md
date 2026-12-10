# HK FreeAPI

HK FreeAPI is an API learning platform built with Node.js, Express, MongoDB, Socket.IO, and Swagger. It provides public APIs, authentication, e-commerce, social media, chat, todo, and kitchen-sink endpoints for frontend and mobile development practice.

## Features

- Public mock APIs for users, products, jokes, books, quotes, meals, media, and more
- JWT authentication with email/password, Google, and GitHub login support
- Todo, e-commerce, social-media, and chat application APIs
- Kitchen-sink endpoints for cookies, redirects, HTTP methods, status codes, uploads, and response inspection
- MongoDB persistence and MongoDB memory-server support for testing
- Swagger API documentation
- Socket.IO real-time chat support
- Playwright API test suite

## Requirements

- Node.js 22 or newer
- npm
- MongoDB for normal local development
- Docker and Docker Compose for containerized development

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```bash
Copy-Item .env.sample .env
```

The minimum required values are:

```env
PORT=8080
MONGODB_URI=mongodb://127.0.0.1:27017
NODE_ENV=development
EXPRESS_SESSION_SECRET=replace-with-a-random-secret
ACCESS_TOKEN_SECRET=replace-with-a-random-secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=replace-with-a-random-secret
REFRESH_TOKEN_EXPIRY=10d
CORS_ORIGIN=http://localhost:3000
FREEAPI_HOST_URL=http://localhost:8080
```

For Docker Compose, use:

```env
MONGODB_URI=mongodb://mongodb:27017
```

Optional email, payment, OAuth, and redirect variables are included in `.env.sample`.

### 3. Start MongoDB

If you use a local MongoDB installation, make sure it is running on port `27017`.

### 4. Run the project

```bash
npm start
```

Open:

- API documentation: http://localhost:8080
- Healthcheck: http://localhost:8080/api/v1/healthcheck

`npm start` uses Nodemon and restarts when source files change.

## Run with In-Memory MongoDB

For development or testing without a separate MongoDB installation:

```bash
npm run start:test-server
```

This starts the API on port `8080` and creates a temporary MongoDB instance on port `10000`.

## Run with Docker

Docker requires a `.env` file in the project root.

```bash
docker compose up --build
```

The API and Swagger UI will be available at http://localhost:8080.

Stop the containers:

```bash
docker compose down
```

To remove persistent MongoDB data:

```bash
docker compose down -v
```

## Testing

Install the Playwright browser once:

```bash
npx playwright install chromium
```

Run the complete API test suite:

```bash
npm run test:playwright
```

The test command starts `npm run start:test-server`, runs tests with one worker, and uses an isolated in-memory MongoDB database.

## API Areas

| Area | Base path |
| --- | --- |
| Health | `/api/v1/healthcheck` |
| Authentication and users | `/api/v1/users` |
| Todo | `/api/v1/todos` |
| E-commerce | `/api/v1/ecommerce` |
| Social media | `/api/v1/social-media` |
| Chat | `/api/v1/chat-app` |
| Public APIs | `/api/v1/public` |
| Kitchen sink | `/api/v1/kitchen-sink` |
| Database seeding | `/api/v1/seed` |

Explore request parameters and response schemas in the Swagger UI.

## Project Structure

```text
src/
  app.js              Express application and middleware
  index.js            Production server entry point
  constants.js        Shared enums and constants
  controllers/        Route request handlers
  db/                 MongoDB connection
  middlewares/        Authentication and error middleware
  models/             Mongoose models
  routes/             API route definitions
  seeds/              Development database seeders
  socket/             Socket.IO setup
  swagger.yaml        Swagger/OpenAPI specification
  validators/         Express-validator validation rules
e2e/                  Playwright tests and memory MongoDB server
examples/             Frontend and kitchen-sink examples
public/               Static files and uploads
```

## Environment Notes

- `.env` is local configuration and is ignored by Git.
- Never commit real secrets or provider credentials.
- Use random values for `EXPRESS_SESSION_SECRET`, `ACCESS_TOKEN_SECRET`, and `REFRESH_TOKEN_SECRET`.
- Set `NODE_ENV=production` in production deployments.
- Set `CORS_ORIGIN=*` only for local testing or intentionally public CORS access.

## Useful Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the server with Nodemon |
| `npm run start:test-server` | Start with in-memory MongoDB |
| `npm run test:playwright` | Run Playwright API tests |
| `npx playwright show-report` | Open the latest HTML test report |

## Contributing

1. Create a feature or fix branch.
2. Make focused changes.
3. Run `npm run test:playwright`.
4. Commit using conventional commit messages.
5. Open a pull request.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for repository contribution guidelines.

## Contact

- LinkedIn: [Hrishikesh Kulkarni](https://www.linkedin.com/in/hrishikesh-kulkarni-52b7b3259/)
- Email: [kulkarnihrishikesh2004@gmail.com](mailto:kulkarnihrishikesh2004@gmail.com)
