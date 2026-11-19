# 🎵 Spoofify — Spotify Clone

Spoofify is a Spotify-inspired music streaming web application built using **React.js, Tailwind CSS, and Python Flask**. It recreates the modern Spotify interface with a responsive design, authentication functionality, and an interactive music player experience.

## ✨ Features

- **Spotify-Inspired UI:** Clean and modern music streaming interface.
- **Responsive Design:** Optimized for desktop, tablet, and mobile screens.
- **Google OAuth:** User authentication using Google login.
- **Music Player:** Interactive music player interface.
- **Player Context:** Global music player state management.
- **Authentication Context:** Centralized authentication state management.
- **Backend Integration:** Python Flask backend.
- **Database Integration:** AWS DynamoDB for storing user information.
- **Toast Notifications:** User feedback using React Toastify.
- **Reusable Components:** Modular React architecture.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Tailwind CSS | Styling and responsive UI |
| Python | Backend development |
| Flask | Backend framework |
| AWS DynamoDB | User data storage |
| Google OAuth | Authentication |
| React Router | Navigation |
| Lucide React | Icons |
| React Toastify | Notifications |

## 📂 Project Structure

```text
Spoofify/
├── src/
│   ├── assets/
│   ├── components/
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── PlayerContext.jsx
│   ├── pages/
│   ├── App.jsx
│   └── main.jsx
│
├── api_server/
│   ├── entry.py
│   └── ...
│
├── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- Python 3.x
- AWS account (for DynamoDB integration)
- Google OAuth credentials

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd Spoofify-cleanup
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Start the Frontend

```bash
npm run dev
```

### 5. Set Up the Backend

```bash
cd api_server
pip install -r requirements.txt
```

Configure your required environment variables and AWS credentials before starting the Flask backend.

Start the backend using your configured Flask entry point.

## 🔐 Environment Variables

Configure the required credentials in your local environment. Never commit secrets to GitHub.

Example:

```env
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
```

## 📸 Screenshots

Add screenshots of:
- Homepage
- Music Player
- Sidebar Navigation
- Login / Authentication
- Responsive Mobile View

## 🔮 Future Improvements

- Playlist creation and management.
- Search functionality.
- Song recommendations.
- User profile management.
- Improved music streaming integration.
- Enhanced mobile experience.

## 👨‍💻 Developer

**Kartik Saini**

Frontend Developer | React.js Developer

---

⭐ If you like this project, consider giving it a star!
