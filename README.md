# Mental Health Backend

## Overview

This project is a backend service for a Mental Health application. It provides APIs for user authentication, mood tracking, journaling, and mental health support features. The backend is designed to be scalable, secure, and easy to integrate with frontend applications.

## Features

* User Authentication (Signup/Login)
* JWT-based Authorization
* Mood Tracking System
* Journal Entry Management
* Secure REST APIs
* Error Handling & Validation

## Tech Stack

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT (JSON Web Tokens)
* bcrypt (Password Hashing)

## Folder Structure

```
mental-health-backend/
│── controllers/
│── models/
│── routes/
│── middleware/
│── config/
│── utils/
│── server.js
│── package.json
```

## Installation

1. Clone the repository:

```
git clone <your-repo-url>
```

2. Navigate to the project folder:

```
cd mental-health-backend
```

3. Install dependencies:

```
npm install
```

4. Create a `.env` file and add:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

5. Run the server:

```
npm run dev
```

## API Endpoints

### Auth Routes

* POST `/api/auth/register` → Register user
* POST `/api/auth/login` → Login user

### Mood Routes

* POST `/api/mood` → Add mood entry
* GET `/api/mood` → Get user moods

### Journal Routes

* POST `/api/journal` → Create journal entry
* GET `/api/journal` → Get all entries

## Security

* Passwords are hashed using bcrypt
* JWT used for secure authentication
* Protected routes using middleware

## Future Improvements

* AI-based mood analysis
* Therapist booking system
* Real-time chat support
* Notifications & reminders

## Author

Anshu Kumar

