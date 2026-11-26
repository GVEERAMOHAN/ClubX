# 🎓 ClubX — College Club Management System

A full-featured **College Club Management System** with **3 user roles**, built using HTML, CSS, JavaScript, and Firebase (Authentication + Firestore).

## 🚀 Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML + CSS + JavaScript |
| Authentication | Firebase Authentication (Email/Password) |
| Database | Cloud Firestore (NoSQL) |

## 👥 User Roles

| Role | Access |
|------|--------|
| **Admin** | Full control — manage clubs, events, announcements, and users |
| **Coordinator** | Manage assigned clubs — events, announcements, and member join requests |
| **Student** | Browse clubs, join/leave clubs, and view events and announcements |

## 📁 Project Structure

```text
clubx/
├── index.html              ← Home + Login + Register
├── student.html            ← Student dashboard
├── coordinator.html        ← Coordinator dashboard
├── admin.html              ← Admin dashboard
├── css/
│   └── style.css           ← All styles
├── js/
│   ├── firebase-config.js  ← Firebase initialization + helpers
│   ├── auth.js             ← Login/Register/Logout
│   ├── student.js          ← Student logic
│   ├── coordinator.js      ← Coordinator logic
│   └── admin.js            ← Admin logic
└── README.md
```

## 🔧 Setup Instructions

### Step 1: Create a Firebase Project

1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Add Project** and enter a project name (e.g., `clubx`).
3. Complete the project creation process.
4. Go to **Project Settings** → **Your Apps** → **Add App**.
5. Select **Web (`</>`)** and register your application.
6. Copy the Firebase configuration object.

### Step 2: Add Firebase Configuration

Open `js/firebase-config.js` and replace the placeholder values with your Firebase project configuration:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "your-app-id"
};
```

### Step 3: Enable Firebase Authentication

1. Open Firebase Console → **Authentication**.
2. Click **Get Started**.
3. Enable the **Email/Password** sign-in method.

### Step 4: Create a Firestore Database

1. Open Firebase Console → **Firestore Database**.
2. Click **Create Database**.
3. Select a suitable database region.
4. Configure the security rules for your application.
5. Click **Enable**.

### Step 5: Create an Admin Account

1. Open `index.html` and register an account as a student or coordinator.
2. Go to Firebase Console → **Firestore Database** → `users` collection.
3. Find your user document using your Firebase Authentication UID.
4. Change the `role` field to `"admin"`.
5. Refresh the application to access the Admin Dashboard.

**Note:** Only trusted administrators should be able to assign admin privileges. Do not allow users to change their own roles.

### Step 6: Run the Project

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

> ⚠️ Firebase requires an HTTP(S) environment. Opening the HTML file directly using `file://` may not work.

## 📊 Firestore Collections

| Collection | Fields |
|------------|--------|
| `users` | name, email, phone, department, year, role, joinedClubs, createdAt |
| `clubs` | name, description, about, icon, coordinatorId, memberCount, createdAt |
| `events` | title, description, clubId, eventDate, time, venue, createdBy, createdAt |
| `announcements` | title, content, clubId, postedBy, createdAt |
| `joinRequests` | studentId, studentName, studentEmail, clubId, status, requestedAt |

## 🏗️ Architecture Diagram

```text
┌────────────────────────────────────────────────────────┐
│                    FRONTEND (Browser)                   │
│                                                        │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │index.html│  │ student.html │  │ coordinator.html │  │
│  │ (Public) │  │  (Student)   │  │  (Coordinator)   │  │
│  └──────────┘  └──────────────┘  └──────────────────┘  │
│                                                        │
│                  ┌──────────────┐                      │
│                  │  admin.html  │                      │
│                  │   (Admin)    │                      │
│                  └──────────────┘                      │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │          JavaScript (auth.js, role-based JS)     │  │
│  └───────────────────────┬──────────────────────────┘  │
└──────────────────────────┼─────────────────────────────┘
                           │ Firebase SDK
┌──────────────────────────┼─────────────────────────────┐
│                 FIREBASE BACKEND                       │
│                                                        │
│  ┌────────────────┐       ┌────────────────────────┐   │
│  │ Firebase Auth  │◄─────►│    Cloud Firestore     │   │
│  │ (Login/Signup) │       │     (NoSQL Database)   │   │
│  └────────────────┘       └────────────────────────┘   │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## 📝 License

This is a college project intended for educational purposes. Free to use and modify for educational purposes.
