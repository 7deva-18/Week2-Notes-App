# Week 2 – Notes App Backend (MERN)

## Mini Project
A REST API for a notes-taking application using Node.js, Express.js and MongoDB. Users can register and log in. Authenticated users can create, read, update and delete their own notes.

## Week 2 topics demonstrated
- Node.js and NPM
- Express.js routing
- MongoDB with Mongoose
- REST API design
- Password hashing with bcrypt
- JWT-based authentication
- CRUD operations

## Project structure
```text
Week2_Notes_App_Backend/
├── server.js
├── package.json
├── .env.example
├── .gitignore
└── src/
    ├── config/db.js
    ├── middleware/authMiddleware.js
    ├── models/User.js
    ├── models/Note.js
    └── routes/
        ├── authRoutes.js
        └── noteRoutes.js
```

## Requirements
- Node.js (LTS)
- npm
- MongoDB local server or MongoDB Atlas account
- Postman (for API testing)

## Setup
1. Open this project folder in a terminal.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy `.env.example` to a new file named `.env`.
4. Set `MONGO_URI` to your MongoDB connection string.
5. Set `JWT_SECRET` to a long, private random value. Do not upload `.env` to GitHub.
6. Start the server:
   ```bash
   npm start
   ```
7. Open `http://localhost:5000/`. The API should return a running message.

## API endpoints

### Authentication (no token required)
| Method | Endpoint | JSON body |
|---|---|---|
| POST | `/api/auth/register` | `{"name":"Demo User","email":"demo@example.com","password":"samplePass123"}` |
| POST | `/api/auth/login` | `{"email":"demo@example.com","password":"samplePass123"}` |

The login response includes a JWT token.

### Notes (JWT required)
For every notes request, add this header:
```text
Authorization: Bearer YOUR_TOKEN
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/notes` | Create a note: `{"title":"First note","content":"Hello"}` |
| GET | `/api/notes` | List your notes |
| GET | `/api/notes/:id` | Read one note |
| PUT | `/api/notes/:id` | Update title and/or content |
| DELETE | `/api/notes/:id` | Delete a note |

## Testing with Postman
1. Register a user.
2. Log in with the same email and password; copy the returned token.
3. Create a note using `POST /api/notes` with the Bearer token.
4. Test `GET`, `PUT`, and `DELETE` using the note ID returned by the API.
5. Try a notes request without a token; it should return HTTP 401.

## Security notes
- Passwords are hashed with bcrypt before saving.
- Notes routes require a valid JWT.
- Each user can access only their own notes.
- Keep `.env` private. Never commit database credentials or JWT secrets.

## Result
A Notes App Backend REST API with user registration, login, JWT-protected routes, and MongoDB CRUD operations has been implemented.

## Student checklist
- [ ] Configure MongoDB connection.
- [ ] Run `npm install` and `npm start`.
- [ ] Test all endpoints in Postman.
- [ ] Add your own screenshots of successful tests if your instructor requires them.
- [ ] Push the project source to your GitHub repository.
