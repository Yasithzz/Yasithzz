<div align="center">

# 🎓 CampusHub

**Campus Event and Club Management System**

A full-stack platform where university students discover campus events, join clubs and register for events, and where club admins create and manage them.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 📌 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Run Locally](#-run-locally)
- [Testing](#-testing)
- [Deployment](#-deployment-mongodb-atlas--vercel)
- [API Overview](#-api-overview)
- [Data Model](#-data-model)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## ✨ Features

- 🔐 **Authentication:** sign up and log in with JWT, passwords hashed with bcrypt
- 👥 **Three roles:** Student, Club admin, Super admin (role-based access control)
- 🔎 **Browse and search** events, filter by club, and see how many seats are left
- 🎟 **Event registration:** register or cancel, with seat limits enforced by an **atomic update**, so two people can never take the last seat and nobody can register twice (unique index)
- 🏛 **Clubs:** join and leave clubs
- 🛠 **Club admins:** create clubs, create, edit and delete events, and view attendee lists
- ⭐ **Super admin:** promote students to club admin
- ✅ **16 integration tests** that run the real API against a real MongoDB, run in CI

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite) |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas (Mongoose) |
| Validation | Zod |
| Auth | JWT, bcrypt |
| Hosting | Vercel (serverless) |
| CI | GitHub Actions |
| Tooling | ESLint |

## 📁 Project Structure

```
CampusHub/
├── .github/workflows/   # CI workflow
├── api/                 # Vercel serverless entry point (wraps the Express app)
├── public/              # Static assets
├── server/              # Express app: routes, Mongoose models, auth, validation (zod)
├── src/                 # React app (pages, components, API client)
├── test/                # API integration tests
├── .env.example
├── vercel.json          # /api/* -> serverless function, everything else -> React app
└── package.json
```

## 🚀 Run Locally

**Requirements:** Node.js 20+ and a MongoDB connection string (a free Atlas cluster or a local MongoDB).

```bash
git clone https://github.com/Yasithzz/CampusHub.git
cd CampusHub
npm install
cp .env.example .env      # then edit .env (MONGODB_URI and JWT_SECRET)
npm run seed              # creates the super admin + demo data (only if the database is empty)
npm run dev               # API on http://localhost:8080, web app on http://localhost:5173
```

Open [http://localhost:5173](http://localhost:5173).

Skip the demo data with `npm run seed -- --no-demo`.

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Super admin | value of `ADMIN_EMAIL` | value of `ADMIN_PASSWORD` in `.env` |
| Club admin | clubadmin@campushub.lk | Club@123 |
| Student | student@campushub.lk | Student@123 |

> Demo accounts are for local development only. Set your own `ADMIN_EMAIL` and `ADMIN_PASSWORD` before seeding a real deployment.

### Other commands

```bash
npm run lint
npm run build
npm test
```

## 🧪 Testing

The test suite runs the real API against a real MongoDB.

> ⚠️ **Tests wipe their database.** Set `MONGODB_TEST_URI` to a throw-away database whose name contains `test` (for example `mongodb://localhost:27017/campushub_test`). Never point it at your real data.

## ☁️ Deployment (MongoDB Atlas + Vercel)

<details>
<summary><b>Step 1: Create the database (MongoDB Atlas)</b></summary>

1. Sign up at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas) and create a free **M0** cluster. The Vercel function region is `iad1` by default, so an AWS `us-east-1` cluster is fastest.
2. **Database Access → Add New Database User:** choose a username and an **alphanumeric** password (special characters must be URL-encoded), with the role *Read and write to any database*.
3. **Network Access → Add IP Address → Allow access from anywhere (0.0.0.0/0).** Vercel uses changing IP addresses, so this is required.
4. **Database → Connect → Drivers:** copy the connection string and put your database name before the `?`:

```
mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/campushub?retryWrites=true&w=majority
```
</details>

<details>
<summary><b>Step 2: Create the first admin account (one time, from your computer)</b></summary>

Put the Atlas string in your local `.env` as `MONGODB_URI`, choose `ADMIN_EMAIL` and `ADMIN_PASSWORD`, then run:

```bash
npm run seed
```

Use `npm run seed -- --no-demo` if you do not want demo clubs and events.
</details>

<details>
<summary><b>Step 3: Deploy on Vercel</b></summary>

1. Go to [vercel.com](https://vercel.com), choose **Add New → Project**, and import the GitHub repository.
2. Framework preset: **Vite** (auto-detected). Leave the build settings as they are.
3. Under **Environment Variables**, add:
   - `MONGODB_URI`: your Atlas connection string
   - `JWT_SECRET`: a long random string, for example the output of:
     ```bash
     node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
     ```
4. Click **Deploy**, then open the `.vercel.app` URL and log in with your admin account.

Every `git push` to `main` redeploys automatically.
</details>

<details>
<summary><b>Troubleshooting</b></summary>

- **"Cannot connect to the database":** Atlas Network Access does not allow 0.0.0.0/0, the username or password in `MONGODB_URI` is wrong, or the database user has no permissions.
- **Login or other API calls fail with 500:** `JWT_SECRET` is missing in the Vercel environment variables. Add it, then redeploy.
- **Changed an environment variable but nothing changed:** environment variables apply to new deployments, so redeploy.
- Check **Vercel → your project → Logs** for the real error message.
</details>

## 📡 API Overview

Send the token as `Authorization: Bearer <token>`.

| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | public | Create a student account |
| POST | `/api/auth/login` | public | Log in, returns a JWT |
| GET | `/api/me` | logged in | Current user |
| GET | `/api/me/events` | logged in | Events I registered for |
| GET | `/api/me/clubs` | logged in | Clubs I joined |
| GET | `/api/me/managed/clubs` | club admin | Clubs I manage |
| GET | `/api/me/managed/events/:id/registrations` | club admin | Attendees of an event |
| GET | `/api/clubs`, `/api/clubs/:id` | public | List / view clubs |
| POST | `/api/clubs` | club admin | Create a club |
| POST / DELETE | `/api/clubs/:id/join` | logged in | Join / leave a club |
| GET | `/api/events?clubId=&q=` | public | List / search events |
| GET | `/api/events/:id` | public | View an event |
| POST | `/api/events` | club admin | Create an event |
| PUT / DELETE | `/api/events/:id` | club admin (own club) | Edit / delete an event |
| POST / DELETE | `/api/events/:id/register` | logged in | Register / cancel |
| GET | `/api/admin/users` | super admin | List users |
| PUT | `/api/admin/users/:id/role` | super admin | Change a user's role |

## 🗄 Data Model

| Collection | Fields |
|---|---|
| `users` | name, email (unique), password hash, role |
| `clubs` | name, nameLower (unique), description, admin → user, members → [user] |
| `events` | title, description, eventDate, venue, capacity, seatsLeft, club → club |
| `registrations` | event → event, user → user, createdAt (unique on event + user) |

## 🗺 Roadmap

- [ ] Email confirmations
- [ ] QR-code check-in
- [ ] Announcements per club
- [ ] Docker image
- [ ] Rate limiting on login

## 👤 Author

**Yasitha Prabodhana**

[![Portfolio](https://img.shields.io/badge/Portfolio-FF7A18?style=for-the-badge&logo=google-chrome&logoColor=white)](https://yasithzz.github.io/yasitha-portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yasitha-subasingha-9251872ab/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yasithzz)

⭐ Star the repo if you found it useful.
