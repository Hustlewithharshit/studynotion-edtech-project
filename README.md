# StudyNotion

StudyNotion is a full-stack e-learning platform built with MongoDB, Express, React, and Node.js. Instructors can organize video lessons into sections and publish courses. Students can browse the catalog, purchase a course, and track their progress as they complete lessons.

## Features

| Role | What you can do |
| --- | --- |
| Student | Browse courses by category, view course details, add courses to a cart, enroll through Razorpay checkout, watch video lessons, and review enrolled courses. |
| Instructor | Create and edit courses, upload thumbnails and videos, organize lessons into sections, and manage published courses from a dashboard. |
| Admin | Create course categories used by instructors and the catalog. |

Accounts support email verification during signup, JWT-based authentication, and password resets by email.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Redux Toolkit, React Router, Tailwind CSS, Axios |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens, bcrypt, email OTP |
| Media uploads | Cloudinary |
| Payments | Razorpay |
| Email | Nodemailer |

## Project structure

```text
public/              Static HTML, icons, and logos
src/
  components/        Shared UI, dashboards, course builder, and player
  pages/             Application pages
  services/          API client and requests
  slices/            Redux state
server/
  config/            MongoDB, Cloudinary, and Razorpay configuration
  controllers/       Request handlers
  middleware/        Authentication and role checks
  models/            MongoDB schemas
  routes/            Express API routes
  mail/              Email templates
  .env.example       Starter template for backend configuration
package.json         Frontend dependencies and project commands
```

## Run locally

### 1. Install dependencies

Open a terminal in the project folder containing `src`, `server`, and `package.json`. The project’s `.nvmrc` specifies Node.js `16.18.0`.

```sh
npm install --legacy-peer-deps
npm --prefix server install
```

### 2. Configure the frontend

Create a `.env` file in the project root, beside `package.json`:

```dotenv
REACT_APP_BASE_URL=http://localhost:4000/api/v1
```

### 3. Configure the backend

Copy `server/.env.example` to `server/.env`. On Windows, run this command in PowerShell from the project root:

```powershell
Copy-Item server/.env.example server/.env
```

Fill in the existing entries and add the Cloudinary and Razorpay settings. Replace each placeholder with your own value.

```dotenv
MONGODB_URL=mongodb://127.0.0.1:27017/studynotion
JWT_SECRET=your_random_signing_secret

MAIL_HOST=your_smtp_host
MAIL_USER=your_smtp_username
MAIL_PASS=your_smtp_password

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
FOLDER_NAME=studynotion

RAZORPAY_KEY=your_razorpay_test_key_id
RAZORPAY_SECRET=your_razorpay_test_key_secret
```

Start MongoDB locally if you use the example database URL, or replace it with your MongoDB Atlas connection string. Email verification requires working SMTP credentials. Keep both `.env` files out of Git.

### 4. Start the application

From the project root, run:

```sh
npm run dev
```

| Service | Local address |
| --- | --- |
| React frontend | http://localhost:3000 |
| Express server | http://localhost:4000 |
| API base URL | http://localhost:4000/api/v1 |

To check your setup, open `http://localhost:4000/` for the server status. Then open `http://localhost:4000/api/v1/course/showAllCategories` to check that the API can read from MongoDB. A fresh database may return an empty category list.

## Try the course workflow

1. **Create a category.** On a fresh database, use an admin account to create a course category. The backend exposes `POST /api/v1/course/createCategory` for this.
2. **Publish a course.** Sign up as an instructor, verify your email, and open `/dashboard/add-course`. Enter the course details, choose a category, upload a thumbnail, and add sections and video lessons.
3. **Enroll as a student.** Sign in with a separate student account, find the published course in the catalog, and complete Razorpay test checkout after applying the configuration below.
4. **Track progress.** Open `/dashboard/enrolled-courses`, select the course, play a lesson, and mark it complete.

## Checkout and password-reset configuration

**Razorpay checkout:** The current frontend reads `process.env.RAZORPAY_KEY` in `src/services/operations/studentFeaturesAPI.js`. Create React App requires a `REACT_APP_` prefix for custom browser variables. Before testing checkout, change that reference to `process.env.REACT_APP_RAZORPAY_KEY` and add the following line to the root `.env`:

```dotenv
REACT_APP_RAZORPAY_KEY=your_razorpay_test_key_id
```

Use the same key ID as the backend and restart the frontend. `RAZORPAY_SECRET` belongs only in `server/.env`.

**Password resets:** `server/controllers/resetPassword.js` contains a fixed frontend address for reset emails. Update it to your frontend URL and preserve the `/update-password/${token}` path so the email opens the correct reset page.

## Build and hosting

Run `npm run build` from the project root to generate the frontend in `build/`. Set `REACT_APP_BASE_URL` to your hosted API URL ending in `/api/v1` before building. Configure the frontend host to serve `index.html` for React Router paths.

Deploy the Express API separately. Install its dependencies from `server/`, configure the backend environment variables on the host, and run `npm start` from that directory.

For backend startup commands, API endpoints, and access requirements, see the [backend README](server/README.md).
