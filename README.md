# NestJS Vacancy Management Project

<p align="center">
  <a href="http://nestjs.com/" target="_blank">
    <img src="https://nestjs.com/img/logo-small.svg" width="120" alt="NestJS Logo" />
  </a>
</p>

A **NestJS backend project** for managing job vacancies, applications, and generating vacancy posts using OpenAI. Supports **user authentication, role-based access, and CRUD operations** for vacancies and applications.

---

## Features

- **User Authentication:** Register and login with JWT tokens.
- **Role-Based Access Control:** Roles: `ADMIN` and `USER`.
- **Vacancy Management:** Admins can create, update, delete vacancies.
- **Application Management:** Users can apply to vacancies; admins can view all applications.
- **Chat AI Module:** Generate job posts automatically using OpenAI GPT API.
- **Secure password hashing** with bcrypt.
- **PostgreSQL database** using Prisma ORM.

---

## Tech Stack

- [NestJS](https://nestjs.com/) (TypeScript, Node.js)
- [PostgreSQL](https://www.postgresql.org/)
- [Prisma ORM](https://www.prisma.io/)
- [JWT Authentication](https://jwt.io/)
- [OpenAI GPT API](https://platform.openai.com/)
- bcrypt for password hashing

---

## Installation

1. **Clone the repository**

```bash
git clone <your-repo-url>
cd <project-folder>
Install dependencies

bash
Copy code
npm install
Set up environment variables

Create a .env file with the following:

env
Copy code
DATABASE_URL="postgresql://username:password@localhost:5432/vacancydb?schema=public"
JWT_SECRET="mySuperSecretKey123"
JWT_EXPIRES="1d"
OPENAI_API_KEY="your_openai_api_key_here"
PORT=3000
Run Prisma migrations

bash
Copy code
npx prisma migrate dev --name init
npx prisma generate
Running the Project
bash
Copy code
# Development mode
npm run start:dev

# Production mode
npm run start:prod
The API will run on http://localhost:3000 (or your specified PORT).

Modules and Endpoints
Auth Module
POST /auth/register – Register a new user.

POST /auth/login – Login and get JWT token.

Vacancy Module
POST /vacancy – Create vacancy (ADMIN only)

GET /vacancy – Get all vacancies

GET /vacancy/:id – Get vacancy by ID

PUT /vacancy/:id – Update vacancy (ADMIN only)

DELETE /vacancy/:id – Delete vacancy (ADMIN only)

Application Module
POST /application/apply – Apply to a vacancy (USER only)

GET /application – Get all applications (ADMIN only)

GET /application/:id – Get application by ID (ADMIN & applicant)

Chat Module
POST /chat/generate – Generate a vacancy post (ADMIN only)

Testing
bash
Copy code
# Unit tests
npm run test

# End-to-end tests
npm run test:e2e
Environment Variables
Variable	Description
DATABASE_URL	PostgreSQL connection string
JWT_SECRET	Secret key for JWT
JWT_EXPIRES	Token expiry duration (e.g., 1d)
OPENAI_API_KEY	OpenAI API key
PORT	Server port (default: 3000)

License
This project is MIT licensed.

