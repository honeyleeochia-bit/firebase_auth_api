# 🔐 Firebase Authentication REST Mini App

A mini web application demonstrating **Firebase Authentication using the REST API**.
The system allows users to **register**, **login**, **logout**, and **access a protected user profile** using **token-based authentication** implemented with **JavaScript fetch() and async/await**.

This project was developed for the **API Final Project (ELEC 3)** and **strictly uses REST endpoints** instead of the Firebase Web SDK.

---

## 🎯 Project Objectives

* Demonstrate real-world REST API integration
* Implement token-based authentication using Firebase
* Practice secure API key handling
* Apply proper input validation and error handling
* Showcase clean UI with authentication state awareness
* Use modular JavaScript without external frameworks

---

## 🔗 API Used

### Firebase Authentication REST API

**Base URL**

```
https://identitytoolkit.googleapis.com/v1
```

---

## 📌 Implemented Endpoints

### 1️⃣ Register User

```
POST /accounts:signUp
```

Creates a new user using email and password.

---

### 2️⃣ Login User

```
POST /accounts:signInWithPassword
```

Authenticates an existing user and returns an ID token.

---

### 3️⃣ Fetch User Profile (Protected)

```
POST /accounts:lookup
```

Retrieves authenticated user details using a valid ID token.

---

## 🔐 Authentication Method

* API Key authentication
* Token-based authorization using ID Token
* Protected endpoint access
* Firebase SDK **not used**

---

## 🧪 Sample JSON Response (Used Fields)

```json
{
  "email": "user@email.com",
  "localId": "USER_ID",
  "idToken": "JWT_TOKEN",
  "expiresIn": "3600"
}
```

Only relevant fields are displayed in the application.

---

## 🛠 Technologies Used

* HTML5
* CSS3 (Dark / Light Mode)
* JavaScript (ES Modules)
* Firebase Authentication REST API

---

## 📂 Project Structure

```
firebase-auth-miniapp/
│
├── index.html    # Application UI
├── style.css     # Styling and themes
├── script.js     # API logic and DOM manipulation
└── config.js     # API key configuration (excluded from GitHub)
```

---

## ▶️ How to Run the Project

1️⃣ Clone the repository:

```
git clone https://github.com/your-username/firebase-auth-miniapp.git
```

2️⃣ Open the project in **Visual Studio Code**

3️⃣ Add your Firebase API key in `config.js`:

```js
export const FIREBASE_API_KEY = "YOUR_API_KEY_HERE";
```

4️⃣ Run the project using **Live Server**

* Right-click `index.html`
* Select **Open with Live Server**

> ⚠️ ES modules require a local server. Opening the file directly will not work.

---

## ⚠️ Important Notes

* Uses Firebase **REST API**, not Firebase SDK
* API keys are **not committed** to GitHub
* Protected endpoints require authentication
* Tokens are stored temporarily using `localStorage`
* Buttons are disabled when authentication is required

---

## 🎥 Demo Video Coverage

The demo video demonstrates:

* User registration
* Login authentication
* Token-based protected profile access
* Error handling (invalid input, failed login)
* Logout functionality
* GitHub repository walkthrough

---

## 🧪 Postman Testing

All API endpoints were tested using **Postman** before integration:

* Successful registration and login
* Invalid credentials
* Unauthorized access
* Error responses (400 / 403)

Screenshots are shown during the demo video.

---

## 🌗 UI Features

* Dark / Light mode toggle
* Disabled actions when unauthenticated
* Clear success and error feedback
* Responsive layout
* Clean card-based UI

---

## 👥 Group Members & Roles

| Member Name | Role                              |
| ----------- | --------------------------------- |
| Member 1    | API & Authentication Handler      |
| Member 2    | JavaScript Logic & Error Handling |
| Member 3    | UI & CSS Designer                 |
| Member 4    | GitHub & Documentation Manager    |

---

## 📜 Credits

Powered by **Firebase Authentication REST API**
Developed for **API Final Project – ELEC 3**

---

## ✅ Project Status

✔ Completed
✔ Tested
✔ Ready for submission

---

### 🎉 Final Note

This project demonstrates **proper REST-based authentication**, clean UI behavior, and secure API handling.
It fully satisfies the **API, UI, GitHub, and Demo** requirements of the course.
