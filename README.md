# Video-Tube

Video-Tube is a comprehensive platform that includes a web frontend, a React Native mobile application built with Expo, and a Node.js backend. It allows users to upload, view, and manage video content seamlessly across web and mobile platforms.

## Repository

- GitHub: https://github.com/Sujalbajaj376/Video-Tube

## video
https://youtu.be/AihbN5_tLbw?si=pOmNeZWwjaJRq3J4

## Features

- User authentication and authorization
- Video upload and streaming
- Responsive web interface
- Cross-platform mobile application
- Video search and categorization

## Technologies Used

- **Backend:** Node.js, Express.js
- **Web Frontend:** HTML, CSS, JavaScript
- **Mobile App:** React Native, Expo
- **Database:** *Specify your database here (e.g., MongoDB, PostgreSQL)*
- **Storage:** *Specify your storage solution here (e.g., AWS S3, Firebase Storage)*

## Monorepo Structure

- `frontend/`: Web app (Vite + React + Tailwind)
- `backend/`: Node.js/Express API + MongoDB
- `app/`: Expo React Native app

## Quick Start

Clone the repository and install dependencies for each package:

```bash
git clone https://github.com/Sujalbajaj376/Video-Tube.git
cd Video-Tube

# Frontend
cd frontend && npm install && npm run dev

# Backend (in a new terminal)
cd ../backend && npm install && npm run dev

# Mobile app (in a new terminal)
cd ../app && npm install && npm run start
```

Ensure required environment variables are configured in each package (see respective `README.md` files or `.env.example` if present).

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is under the license specified in each package. If missing, default to MIT.
