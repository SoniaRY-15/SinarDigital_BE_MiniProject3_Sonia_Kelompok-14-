# Pet Adoption Platform — Final Backend Project 🐾

Disclaimer: Github Copilot used on this project (like, most of them are made by Github copilot)...

---

## Features

- User registration & login with JWT (bcrypt password hashing)
- Protected endpoints (Bearer token)
- CRUD for Pets (create/read/list/update/delete)
- File upload for pet images (stored in `/uploads`, path saved in DB)
- Prisma ORM (MySQL support in examples; PostgreSQL or SQLite possible)
- Request validation and global error handling
- Seeder to populate sample users and pets
- Simple rate limiter middleware (development use)

---

## Repository Structure (important)

TPM_BE_MiniProject3_[YOUR_NAME]_[CLASS]/
- prisma/
  - schema.prisma
  - migrations/
  - seed.js
- src/
  - controllers/
    - auth/
      - authController.js
      - userController.js
    - api/
      - petController.js
  - routes/
    - index.js
    - auth/
      - authRoutes.js
    - api/
      - petRoutes.js
  - middlewares/
    - auth.js
    - rateLimiter.js
    - upload.js
    - errorHandler.js
    - validator.js
  - utils/
    - prismaClient.js
    - jwt.js
    - response.js
    - helpers.js
  - config/
    - multer.js
    - email.js (optional)
- uploads/ (images saved here)
- tests/
  - api.postman_collection.json (optional)
- .env
- .env.example
- .gitignore
- package.json
- app.js
- server.js
- README.md

---

## Quick Start

Prerequisites:
- Node.js (16+)
- npm
- MySQL (or choose SQLite/Postgres)

1. Clone repo and install dependencies
   ```bash
   git clone <your-repo-url>
   cd TPM_BE_MiniProject3_[YOUR_NAME]_[CLASS]
   npm install
   ```

2. Environment variables
   - Copy `.env.example` to `.env` and edit values:
     ```bash
     cp .env.example .env
     ```
   - Example `.env` (MySQL):
     ```
     PORT=3000
     DATABASE_URL="mysql://root:yourpassword@localhost:3306/pet_adoption_db"
     JWT_SECRET="your_long_random_secret"
     JWT_EXPIRES_IN="2h"
     ```
   - Alternative (SQLite quick test):
     ```
     PORT=3000
     DATABASE_URL="file:./dev.db"
     JWT_SECRET="your_long_random_secret"
     JWT_EXPIRES_IN="2h"
     ```

   Important: Do NOT commit `.env`. It's included in `.gitignore`.

3. Create the database (MySQL)
   - Using CLI:
     ```bash
     # login to MySQL and create DB
     mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS pet_adoption_db;"
     ```
   - If using a GUI (MySQL Workbench), create `pet_adoption_db` manually.

4. Prisma setup
   ```bash
   npx prisma generate
   npx prisma migrate dev --name init
   # or: npx prisma db push   (if you don't want migration files)
   ```

5. Seed sample data
   ```bash
   npm run prisma:seed
   # or
   node prisma/seed.js
   ```
   Seeder creates at least 5 users and ~20 pets (no images).

6. Start server
   ```bash
   npm run dev
   # or
   npm start
   ```
   Server runs at: `http://localhost:3000` (or `PORT` in .env)

---

## API Endpoints (JSON responses)

Base path for API: `/api`

### Authentication

- POST /api/auth/register
  - Registers a new user. Password is hashed (bcrypt).
  - Body (JSON):
    ```json
    {
      "email": "user@example.com",
      "password": "password123",
      "name": "Full Name"
    }
    ```
  - Response: 201 created (user id/email)

- POST /api/auth/login
  - Login and receive JWT token
  - Body (JSON):
    ```json
    {
      "email": "user@example.com",
      "password": "password123"
    }
    ```
  - Response: 200 { data: { token: "JWT_TOKEN" } }

- POST /api/auth/logout
  - Stateless logout (client should delete token)
  - Protected (requires token)
  - Response: 200 success

- GET /api/auth/profile
  - Protected — returns logged-in user's profile (id, email, name)

Authorization: protected routes require header:
```
Authorization: Bearer <JWT_TOKEN>
```

---

### Pet Resource (public read, protected write/update/delete)

- GET /api/pets
  - List pets with pagination query params: `?page=1&limit=10`
  - Response includes meta (total, page, pages) and pets array.

- GET /api/pets/:id
  - Get a pet by id

- POST /api/pets
  - Protected (must be logged-in)
  - Create a pet with optional image upload (multipart/form-data)
  - Form fields:
    - name (text) — required
    - type (text) — required
    - description (text) — optional
    - ageYears (number) — optional, default 0
    - ageMonths (number) — optional 0–11
    - image (file) — optional (field name `image`)
  - Example curl (with image):
    ```bash
    curl -X POST http://localhost:3000/api/pets \
      -H "Authorization: Bearer <TOKEN>" \
      -F "name=Buddy" \
      -F "type=Dog" \
      -F "description=Friendly dog" \
      -F "ageYears=1" \
      -F "ageMonths=3" \
      -F "image=@/path/to/image.jpg"
    ```

- PUT /api/pets/:id
  - Protected (owner only)
  - Update fields (multipart/form-data supported for replacing image)
  - If you upload a new image, the old one is deleted from `/uploads/`

- DELETE /api/pets/:id
  - Protected (owner only)
  - Deletes pet record and removes image file if present

---

## File Uploads

- Uploaded images are stored in `/uploads` (project root).
- Database stores `imagePath` like `/uploads/yourfile.jpg`.
- Image files are served statically at:
  `http://localhost:3000/uploads/<filename>`
- Max file size (configurable) — typically 5MB in middleware.

Note: `/uploads` is in `.gitignore` to avoid committing binary files.

---

## Validation & Security

- Passwords hashed with bcrypt (`SALT_ROUNDS = 10`).
- JWTs signed with `JWT_SECRET` and expiry `JWT_EXPIRES_IN` (e.g., `2h`).
- Protected endpoints check token and attach `req.user`.
- Update/Delete pet endpoints verify ownership (only creator can modify).
- Global error handler returns JSON error responses.
- Basic in-memory rate limiter for demo (not suitable for production).
- Use HTTPS in production and store secrets safely (not in `.env` committed to repo).

---

## Seeder & Test Data

- Seeder script: `prisma/seed.js`
- Run: `npm run prisma:seed` or `node prisma/seed.js`
- Creates 5 users:
  - Emails: `user1@example.com`, `user2@example.com`, ...
  - Password in seeder may be plain (for quick testing). After seeding you can login with those credentials if seeder uses hashed passwords; check seed implementation for details.

---

## Postman / Tests

- A Postman collection (`tests/api.postman_collection.json`) can be included to test endpoints:
  - Register → Login → Set token in Authorization → Create pet (with image) → List → Get → Update → Delete

---

## Troubleshooting

- "Cannot find module 'dotenv'" → run `npm install dotenv`
- Prisma connection errors:
  - Check `DATABASE_URL` in `.env`
  - Ensure MySQL server is running and database exists
- Migration errors:
  - If stuck, use `npx prisma db push` as a shortcut for development
- Image upload errors:
  - Ensure `uploads/` exists (middleware should create it) and file is an image
- JWT errors:
  - Ensure `JWT_SECRET` is set in `.env` and matches environment used when generating the token

---

## Notes

- This project was helped by Github Copilot as I don't understand much on how to do this (masih pemula, maaf kak). Apologies if some parts need tweaks

---

## Useful Commands Summary

```bash
# install
npm install

# generate Prisma client
npx prisma generate

# create/apply migrations (first time)
npx prisma migrate dev --name init

# or push schema without migrations (dev)
npx prisma db push

# open Prisma Studio
npx prisma studio

# seed
npm run prisma:seed
# (or) node prisma/seed.js

# start server (dev)
npm run dev

# start server (prod)
npm start
```
- Generate sample Postman collection,
- Create example frontend form,
- Help debug any runtime errors step-by-step.
