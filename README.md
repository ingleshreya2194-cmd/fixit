# FIXIT – Home Repair Services Platform

> Quick, Reliable Repairs Done Right At Home.

## 📁 Project Structure

```
fixit-project/
├── backend/
│   ├── server.js              ← Main server entry point
│   ├── db.js                  ← SQLite database setup & seed
│   ├── middleware/
│   │   └── auth.js            ← Session authentication middleware
│   ├── routes/
│   │   ├── auth.js            ← Register, login, OTP, logout
│   │   ├── categories.js      ← Service categories API
│   │   ├── providers.js       ← Provider profiles & jobs API
│   │   ├── requests.js        ← Repair tickets & messages API
│   │   ├── notifications.js   ← User notifications API
│   │   └── admin.js           ← Admin dashboard API
│   └── utils/
│       ├── email.js           ← Nodemailer email/OTP sender
│       ├── helpers.js         ← Password hash, tokens, response helpers
│       └── upload.js          ← Multipart file upload parser
│
├── frontend/
│   ├── index.html             ← Home page
│   ├── css/
│   │   └── style.css          ← All global styles & CSS variables
│   ├── js/
│   │   ├── api.js             ← Fetch API client + Toast/Modal helpers
│   │   ├── auth.js            ← Auth state management
│   │   └── notifications.js   ← Notification bell & dropdown
│   └── pages/
│       ├── auth.html          ← Sign In / Register / OTP / Reset Password
│       ├── categories.html    ← Browse all service categories
│       ├── find-pros.html     ← Find & hire professionals
│       ├── dashboard.html     ← Customer dashboard (tickets, profile)
│       ├── provider-dashboard.html ← Provider dashboard (jobs, profile)
│       └── admin.html         ← Admin panel (users, providers, tickets)
│
├── uploads/
│   ├── avatars/               ← User profile photos
│   ├── documents/             ← Provider verification documents
│   └── tickets/               ← Repair request photos
│
├── .env.example               ← Environment variables template
├── .gitignore
├── package.json
├── render.yaml                ← Render.com deployment config
└── README.md
```

## 🚀 Features

- **Customer**: Register, report repair problems, track tickets, chat with providers, leave reviews
- **Provider**: Create profile, accept/reject jobs, update job status, send price proposals
- **Admin**: Verify providers, manage users, view all tickets, moderate reviews
- **Email OTP**: Registration & password reset via email (auto-verified if SMTP not set)

## ⚙️ Setup (Local Development)

```bash
# 1. Install dependencies
npm install

# 2. Create .env file
copy .env.example .env
# Edit .env with your settings

# 3. Start server
npm start
# Server runs at http://localhost:3000
```

## 🌐 Deploy to Render

1. Push this folder to a GitHub repository
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Set these environment variables in Render dashboard:
   - `NODE_ENV` = `production`
   - `SESSION_SECRET` = (any long random string)
   - `ADMIN_EMAIL` = `admin@fixit.com`
   - `ADMIN_PASSWORD` = `Admin@123456`
5. Click **Deploy**

## 🔑 Default Admin Login

- **Email**: `admin@fixit.com`
- **Password**: `Admin@123456`

## 🛠️ Tech Stack

- **Backend**: Node.js (pure, no Express) + SQLite (`node:sqlite`)
- **Frontend**: Vanilla HTML/CSS/JS (no frameworks)
- **Auth**: Session cookies + SHA-256 hashing
- **Email**: Nodemailer (optional SMTP)
- **Hosting**: Render.com (free tier)

> **Note**: Requires Node.js v22.5.0 or higher (for `node:sqlite` built-in module)
