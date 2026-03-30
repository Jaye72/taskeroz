# ☀️ My Day — Task Manager

> **Your tasks, everywhere you go.** A clean, minimal Progressive Web App (PWA) for daily task management with real-time cloud sync, push notifications, and installable mobile support.

---

## 🌐 Live Demo

| | |
|---|---|
| **Live URL** | 🔗 _(https://taskeroz.netlify.app/)_ |

---

## 📸 Screenshots

> _Replace the placeholders below with your Google Drive image links._

| Auth Screen | Task Dashboard |
|---|---|
| ![Auth Screen](YOUR_GOOGLE_DRIVE_LINK_HERE) | ![Dashboard](YOUR_GOOGLE_DRIVE_LINK_HERE) |

| Add Task | Mobile Notification |
|---|---|
| ![Add Task](YOUR_GOOGLE_DRIVE_LINK_HERE) | ![Notification](YOUR_GOOGLE_DRIVE_LINK_HERE) |

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Installation](#setup--installation)
- [Step-by-Step Usage Guide](#step-by-step-usage-guide)
- [PWA Installation (Mobile)](#pwa-installation-mobile)
- [Notifications](#notifications)
- [Firebase Configuration](#firebase-configuration)
- [Deployment](#deployment)

---

## Overview

**My Day** is a single-file Progressive Web App that helps you manage your daily tasks with priorities, due dates, and timed reminders. Tasks are stored in the cloud via Firebase Firestore, meaning your data syncs instantly across all your devices. The app works on desktop browsers and can be installed on Android/iOS like a native app — with background notifications even when the screen is off.

---

## ✨ Features

- **Authentication** — Email/password sign-up & login + Google OAuth, with email verification and password strength indicator
- **Task Management** — Add, edit, delete, and mark tasks as done with a single tap
- **Priority Levels** — Three levels: 🔥 Urgent, ⚡ Normal, 🍃 Chill — each with distinct color coding
- **Due Dates & Times** — Assign a date and optional time to any task
- **Timed Notifications** — Browser push notifications and Service Worker background alerts at the exact scheduled time
- **Live Search** — Filter tasks in real time by keyword
- **Date Filter** — Filter all tasks by a specific date using the calendar picker
- **Progress Bar** — Visual indicator of how many tasks are completed today
- **Dynamic Greeting** — Time-aware greeting (Good morning / afternoon / evening)
- **Edit Modal** — Edit task text, date, time, and priority without leaving the page
- **Account Panel** — View profile info and change password in-app
- **PWA Installable** — Add to home screen on Android (Chrome install banner) and iOS (Safari share sheet instructions)
- **Background Notifications** — Service Worker ensures reminders fire even when the app is closed or the screen is off
- **Confetti Burst** — Fun particle animation when a task is checked off
- **Toast Alerts** — Non-intrusive feedback messages for all actions

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES5 compatible) |
| Font | Google Fonts — Nunito |
| Auth | Firebase Authentication (Email/Password + Google) |
| Database | Firebase Firestore (real-time NoSQL cloud database) |
| Offline/Background | Service Worker API (`sw.js`) |
| PWA | Web App Manifest (inline), `beforeinstallprompt` API |
| Notifications | Web Notifications API + Service Worker push |
| Hosting | Any static host (Netlify, Vercel, Firebase Hosting, GitHub Pages) |

---

## 📁 Project Structure

```
my-day/
├── index.html      # Entire app — HTML, CSS, and JS in one self-contained file
├── sw.js           # Service Worker — handles background task notifications
└── icon-192.png    # App icon used for notifications and PWA manifest
```

> **Note:** The PWA manifest is embedded inline in `index.html` as a base64 data URI — no separate `manifest.json` needed.

---

## ⚙️ Setup & Installation

### Prerequisites

- A modern browser (Chrome, Edge, Firefox, Safari)
- A [Firebase](https://firebase.google.com/) account (free tier is sufficient)
- A static file host (Netlify, Vercel, GitHub Pages, etc.) **or** a local server

### 1. Clone or Download

```bash
git clone https://github.com/YOUR_USERNAME/my-day.git
cd my-day
```

Or simply download `index.html` and `sw.js` into the same folder.

### 2. Set Up Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Authentication**:
   - Go to **Authentication → Sign-in method**
   - Enable **Email/Password**
   - Enable **Google** (optional but recommended)
3. Enable **Firestore Database**:
   - Go to **Firestore Database → Create database**
   - Start in **Production mode**
   - Add this security rule:
     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /users/{userId}/tasks/{taskId} {
           allow read, write: if request.auth != null && request.auth.uid == userId;
         }
       }
     }
     ```
4. Go to **Project Settings → Your apps → Web app** and copy your Firebase config.

### 3. Add Your Firebase Config

Open `index.html` and replace the existing `firebaseConfig` object (around line 770):

```js
const firebaseConfig = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

### 4. Add the App Icon

Place a `icon-192.png` (192×192 pixels) in the same directory. This is used for:
- Browser notification icons
- PWA home screen icon

### 5. Run Locally

Service Workers require HTTPS or `localhost`. Use any local server:

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .

# VS Code
# Install "Live Server" extension → right-click index.html → Open with Live Server
```

Then open `http://localhost:8080` in your browser.

---

## 📖 Step-by-Step Usage Guide

### Step 1 — Create an Account

1. Open the app in your browser.
2. You'll see the **Auth screen** with two tabs: **Sign Up** and **Log In**.
3. On the **Sign Up** tab:
   - Enter your **Name**, **Email**, and **Password** (minimum 6 characters).
   - Watch the password strength bar as you type.
   - Click **Create Account**.
4. A verification email will be sent. Check your inbox and click the link.
5. You can also sign in instantly using **Continue with Google**.

### Step 2 — Log In

1. Switch to the **Log In** tab.
2. Enter your email and password, then click **Log In**.
3. If you forgot your password, click **Forgot password?** — a reset email will be sent.

### Step 3 — Add a Task

1. Once logged in, you'll see the main **Dashboard**.
2. Click the text area that says **"What's on your plate today?"** and type your task.
3. Choose a **priority**:
   - 🔥 **Urgent** — high priority (red border)
   - ⚡ **Normal** — medium priority (amber border)
   - 🍃 **Chill** — low priority (blue border)
4. Set a **Date** (defaults to today) and optionally a **Time** for a reminder.
5. Click **+ Add**. The task appears instantly in your list.

> 💡 **Tip:** Press `Enter` in the text area to add the task quickly (without Shift).

### Step 4 — Manage Tasks

| Action | How |
|---|---|
| ✅ Mark done | Click the circle checkbox on the left of a task |
| ✏️ Edit task | Click the **pencil icon** on the task card |
| 🗑️ Delete task | Click the **trash icon** → confirm in the dialog |
| 🔍 Search | Type in the search bar to filter tasks in real time |
| 📅 Filter by date | Click the calendar icon next to search to pick a date |
| ❌ Clear filter | Click the **✕ Clear** button that appears when a filter is active |

### Step 5 — View Progress

The **progress bar** at the top shows how many of today's tasks are completed. The label updates live as you check items off.

### Step 6 — Account Settings

1. Click your **name/avatar pill** in the top-left corner.
2. The **Account modal** opens, showing your name, email, and verification status.
3. To change your password, enter a new one and click **Update password**.
4. To **log out**, click the **Sign out** button in the top bar.

---

## 📱 PWA Installation (Mobile)

### Android (Chrome)

1. Open the app in Chrome.
2. After a few seconds, a banner appears at the bottom: **"Install My Day"**.
3. Tap **Install** → the app is added to your home screen.
4. Open it from the home screen — it runs like a native app (no browser chrome).

### iOS (Safari)

1. Open the app in Safari.
2. After a few seconds, instructions appear at the bottom.
3. Tap the **Share button** (⎋) at the bottom of Safari.
4. Scroll down and tap **"Add to Home Screen"**.
5. Tap **Add** — the app icon appears on your home screen.
6. Open from the home screen for full-screen mode and notifications.

---

## 🔔 Notifications

My Day uses a **two-layer notification system** to ensure reliability:

### Layer 1 — Browser Notifications (tab open)
When you set a time on a task, a `setTimeout` fires a native browser notification at that exact time — as long as the tab is open.

### Layer 2 — Service Worker (background / screen off)
The Service Worker (`sw.js`) runs independently of the browser tab. On every page load, all scheduled tasks are handed off to the SW. It maintains its own timers and fires notifications even when:
- The tab is closed
- The browser is minimized
- The phone screen is off (Android/Chrome only)

### Granting Permission

- When you set a time on a task for the first time, the app automatically asks for notification permission.
- If you accidentally denied permission, re-enable it in your browser/phone settings:
  - **Chrome desktop:** Click the lock icon in the address bar → Notifications → Allow
  - **Android Chrome:** Settings → Site Settings → Notifications → find the site → Allow

---

## 🔥 Firebase Configuration

Tasks are stored in Firestore under this path:

```
users/{userId}/tasks/{taskId}
```

Each task document contains:

| Field | Type | Description |
|---|---|---|
| `text` | string | Task description |
| `priority` | string | `"high"`, `"medium"`, or `"low"` |
| `date` | string | ISO date — `"YYYY-MM-DD"` |
| `time` | string | 24h time — `"HH:MM"` (optional) |
| `done` | boolean | Completion status |
| `createdAt` | timestamp | Firestore server timestamp |

---

## 🚀 Deployment

Since the entire app is two static files, it can be deployed to any static host:

### Netlify (Recommended)

```bash
# Drag and drop your project folder into netlify.com/drop
# OR use the CLI:
npm install -g netlify-cli
netlify deploy --prod --dir .
```

### Vercel

```bash
npm install -g vercel
vercel --prod
```

### GitHub Pages

1. Push your files to a GitHub repository.
2. Go to **Settings → Pages → Source → main branch / root**.
3. Your app is live at `https://YOUR_USERNAME.github.io/REPO_NAME`.

> ⚠️ **HTTPS is required** for Service Workers and Web Notifications to work. All the hosts above provide HTTPS automatically.

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built with ☀️ — no frameworks, no build tools, just the web platform.*
