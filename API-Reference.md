# 📡 API Reference

This app is built with FastAPI. View `/docs` in the browser for full Swagger UI.

---

## Main Endpoints

| Method | Endpoint         | Description                     |
|--------|------------------|---------------------------------|
| POST   | `/login`         | User login                      |
| POST   | `/register`      | User registration               |
| POST   | `/upload-pdf`    | Upload PDF and get trivia       |
| POST   | `/save-score`    | Save game score                 |
| GET    | `/scores`        | Get user's game history         |
| GET    | `/`              | Home page                       |
| GET    | `/upload`        | Upload page                     |
| GET    | `/logout`        | Clear token cookie              |

Authentication is cookie-based using JWT.