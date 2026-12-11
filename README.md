# ⚡ BlinkURL – Scalable and High-Speed URL Shortening Platform

BlinkURL is a fast and scalable URL shortening application built to provide reliable availability and minimal redirection delays. It combines **Redis-based caching** for quicker URL lookups with **Base62 encoding and atomic counters** to create unique short URLs without the risk of collisions.

## ✨ Key Features

### 1. User Authentication and Security

Provides a secure authentication system that allows users to create accounts and log in safely.

- Passwords are hashed using **Bcrypt** to protect user credentials.
- **JSON Web Tokens (JWT)** are used to handle user authentication and session management.

### 2. Optimized URL Redirection

The application is designed to make URL redirection as efficient as possible by prioritizing Redis for frequently accessed links.

- **Cache Hit:** If the requested short URL exists in Redis, the destination URL is retrieved directly from memory, resulting in a quick redirect.
- **Cache Miss:** If the URL is not present in the cache, the application retrieves it from MongoDB, stores it in Redis for future requests, and then redirects the user.

### 3. Unique Short URL Generation

BlinkURL avoids relying on random string generation by implementing a **distributed ID generation mechanism**.

- **How it works:** An atomic counter maintained in Redis assigns a unique numerical identifier to every newly created URL. This identifier is subsequently encoded into a fixed-length, 7-character Base62 string.
- This approach ensures that generated short links remain unique and prevents collisions.

### 4. Rate Limiting and Abuse Protection

Includes request throttling to prevent excessive usage, spam, and unnecessary server load.

- **Request Limits:** Users can create only a predefined number of short links within a specific time interval (for example, 10 URLs per minute).
- This helps maintain service stability and protects backend resources from overloading.

### 5. Interactive User Dashboard

Offers a simple and responsive dashboard through which users can:

- Enter long URLs and generate their shortened versions.
- Access newly generated short links immediately.
- View and manage their previously created URLs.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js (Vite), CSS3 |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Caching Layer | Redis |
| Authentication | JWT (JSON Web Tokens), Bcrypt |

## 🚀 Getting Started

Use the instructions below to download, configure, and run BlinkURL on your local machine.

### Prerequisites

Make sure the following tools and services are available before proceeding:

- Node.js (version 14 or above)
- MongoDB (local installation or MongoDB Atlas)
- Redis Server (local setup, Docker container, or cloud-hosted instance)

### Installation and Setup

**1. Clone the Repository**

Download the project source code and move into its root directory.

```bash
git clone https://github.com/RaunakRajTiwari/BlinkURL.git
cd BlinkURL
```

**2. Install Backend Dependencies**

Navigate to the backend directory and install the required Node.js packages.

```bash
cd backend
npm install
```

**3. Set Up Environment Variables**

Create a `.env` file inside the `backend/` directory and configure the following variables with your respective credentials and service URLs.

```env
PORT=
MONGO_URI=
REDIS_URL=
JWT_SECRET=
BASE_URL=
```

**4. Launch the Backend Server**

Start the backend application in development mode.

```bash
npm run dev
```

**5. Install Frontend Dependencies**

Open another terminal window, navigate to the frontend directory, and install its dependencies.

```bash
cd ../frontend
npm install
```

**6. Start the Frontend Application**

Run the following command to launch the frontend development server.

```bash
npm run dev
```

Once both servers are running, you can access the BlinkURL application through the local development URL provided by Vite.
