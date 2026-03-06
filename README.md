# 💕 Sweet Memories Slam Book — Deployment Guide

## Files in this package
```
backend/
  server.js        ← Express + MongoDB API
  package.json     ← Node dependencies
  .env.example     ← Environment variables template
frontend/
  index.html       ← The entire frontend (single file)
README.md          ← This file
```

---

## STEP 1 — MongoDB Atlas (Free Cloud Database)

1. Go to https://www.mongodb.com/atlas → Sign up free
2. Create a **free cluster** (choose M0 / Free tier)
3. Go to **Database Access** → Add New Database User
   - Username: e.g. `slambookuser`
   - Password: something strong, save it!
   - Role: **Read and Write to any database**
4. Go to **Network Access** → Add IP Address → `0.0.0.0/0` (Allow from anywhere)
5. Go to your cluster → Click **Connect** → **Drivers**
6. Copy the connection string — looks like:
   ```
   mongodb+srv://slambookuser:YOURPASSWORD@cluster0.abc123.mongodb.net/?retryWrites=true&w=majority
   ```
7. Add `/slambook` before the `?` to name your database:
   ```
   mongodb+srv://slambookuser:YOURPASSWORD@cluster0.abc123.mongodb.net/slambook?retryWrites=true&w=majority
   ```
   **Save this string — you'll need it in Step 2.**

---

## STEP 2 — Deploy Backend to Render (Free)

1. Create a GitHub repository and upload the contents of the `backend/` folder
   (server.js + package.json)

2. Go to https://render.com → Sign up free

3. Click **New** → **Web Service** → Connect your GitHub repo

4. Configure:
   - **Name**: `slambook-backend` (or anything you like)
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`

5. Scroll to **Environment Variables** → Add:
   ```
   MONGODB_URI = mongodb+srv://slambookuser:YOURPASSWORD@cluster0.abc123.mongodb.net/slambook?retryWrites=true&w=majority
   PORT = 5000
   ```

6. Click **Create Web Service** — Render builds and deploys it

7. Once deployed, you get a URL like:
   ```
   https://slambook-backend.onrender.com
   ```
   **Save this URL — you'll need it in Step 3.**

   > ⚠️ Free Render services "sleep" after 15 min of inactivity.
   > First load may take 30–60 seconds to wake up. This is normal!

---

## STEP 3 — Update Frontend with Your Backend URL

Open `frontend/index.html` in any text editor (Notepad, VS Code, etc.)

Find this line near the bottom (inside the `<script>` tag):
```javascript
const API_BASE  = 'https://YOUR-APP-NAME.onrender.com/api';
```

Replace it with your actual Render URL:
```javascript
const API_BASE  = 'https://slambook-backend.onrender.com/api';
```

Save the file.

---

## STEP 4 — Deploy Frontend to Netlify (Free)

1. Go to https://app.netlify.com/drop
2. Drag and drop your `frontend` folder (the one containing index.html)
3. Netlify instantly gives you a link like:
   ```
   https://sweet-memories-xyz.netlify.app
   ```
4. Share this link with your friends! 💕

---

## Changing the Password

In `frontend/index.html`, find:
```javascript
const OWNER_PWD = 'sweetmemories';
```
Change `sweetmemories` to whatever password you want.

---

## Summary

| What | Service | Cost |
|------|---------|------|
| Database | MongoDB Atlas | Free forever (512 MB) |
| Backend API | Render.com | Free (sleeps when idle) |
| Frontend | Netlify | Free forever |

---

## Testing Locally

If you want to test on your own computer first:

```bash
# Install Node.js from https://nodejs.org first

# Backend
cd backend
npm install
# Create a .env file with: MONGODB_URI=your_atlas_url
node server.js
# → Running on http://localhost:5000

# Frontend
# In index.html, set: const API_BASE = 'http://localhost:5000/api';
# Then open index.html in your browser
```
