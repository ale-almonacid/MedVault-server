# MedVault — Server

REST API for **MedVault**, a shared place for a family's medical records.

- Accounts with sign up, log in and JWT authentication.
- Medical profiles (one per person you look after), each with its own categories.
- Documents (PDF or image) uploaded to Cloudinary, with title, date, category, language and notes.
- Sharing: the owner of a profile can give other users **editor** or **viewer** access by email, change it or remove it.

**Live API:** https://med-vault-server-red.vercel.app

**Stack:** Node.js · Express · MongoDB + Mongoose · JWT + bcrypt · Multer + Cloudinary

The frontend lives in [MedVault-client](https://github.com/ale-almonacid/MedVault-client).

---

## Getting started

You need Node.js 20+, a MongoDB database and a Cloudinary account.

```bash
npm install
cp .env.example .env    # then fill in the values below
npm run dev             # runs on http://localhost:5005
```

| Variable | Value |
|---|---|
| `PORT` | Port to run on, e.g. `5005` |
| `ORIGIN` | The client's URL, e.g. `http://localhost:5173` (for CORS) |
| `MONGODB_URI` | Your MongoDB connection string |
| `TOKEN_SECRET` | Any long random string, used to sign the JWTs |
| `CLOUDINARY_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET` | Your Cloudinary credentials |

---

## Data model

| Model | Main fields |
|---|---|
| `User` | email, password (hashed with bcrypt), username, avatar |
| `MedicalProfile` | subjectName, description, categories, `editors` and `viewers` (lists of users) |
| `Document` | title, date, category, fileUrl, language, notes, medicalProfile, uploadedBy |

Permissions live on the profile. Only editors can change it, upload or share it. Viewers can only read. A user is never in both lists: changing a role moves them from one to the other.

---

## Endpoints

All routes start with `/api`. Everything except sign up and log in needs an `Authorization: Bearer <token>` header.

**Auth**

| Method | Route | What it does |
|---|---|---|
| POST | `/auth/signup` | Create an account |
| POST | `/auth/login` | Log in, returns a JWT |
| GET | `/auth/verify` | Check that a token is valid |

**Users**

| Method | Route | What it does |
|---|---|---|
| GET | `/users/me` | Your account |
| PATCH | `/users/me` | Change your username |
| PATCH | `/users/me/avatar` | Upload a new avatar |
| PATCH | `/users/me/change-password` | Change your password |
| PATCH | `/users/me/change-email` | Change your email |
| DELETE | `/users/me` | Delete your account |

**Medical profiles**

| Method | Route | What it does |
|---|---|---|
| GET | `/medical-profiles` | Profiles you can edit or view |
| GET | `/medical-profiles/:id` | One profile |
| POST | `/medical-profiles` | Create a profile (you become its editor) |
| PATCH | `/medical-profiles/:id` | Edit it |
| DELETE | `/medical-profiles/:id` | Delete it |
| POST | `/medical-profiles/:id/share` | Share it by email as `editor` or `viewer` |
| PATCH | `/medical-profiles/:id/share/:userId` | Change someone's role |
| DELETE | `/medical-profiles/:id/share/:userId` | Remove someone's access |

**Documents**

| Method | Route | What it does |
|---|---|---|
| GET | `/documents?medicalProfile=<id>&category=<id>` | Documents of a profile, optionally of one category |
| GET | `/documents/:id` | One document |
| POST | `/documents` | Upload a document (form-data, field `file`) |
| PATCH | `/documents/:id` | Edit it or replace the file |
| DELETE | `/documents/:id` | Delete it, and the file on Cloudinary |

---

## Project structure

```
server.js        Starts the app
config/          Express middleware: CORS, logger, body parsers
db/              MongoDB connection
models/          User, MedicalProfile, Document
routes/          auth, users, medical-profiles, documents
middleware/      JWT check, Cloudinary upload
errors/          Error handling
```

Built on the Ironhack Express server template. Deployed on Vercel.

## Author

**Alejandra Almonacid**, Product Designer in Berlin · [Portfolio](https://www.alejandraalmonacid.com) · [LinkedIn](https://www.linkedin.com/in/alejandraalmonacid/)
