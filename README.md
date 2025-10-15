# 📰 NextLevel Blog App 🚀

A next‑generation blog platform built with Laravel + React + Tailwind.
Designed for creators, developers, and readers — fast, modern, and intelligent.

<p align="left">
	<a href="https://github.com/LAHI-RU/NextLevel-Blog-App"><img alt="Repo" src="https://img.shields.io/badge/GitHub-NextLevel--Blog--App-181717?logo=github" /></a>
	<img alt="PHP" src="https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white" />
	<img alt="Laravel" src="https://img.shields.io/badge/Laravel-12-red?logo=laravel&logoColor=white" />
	<img alt="Node" src="https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white" />
	<img alt="Vite" src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white" />
	<img alt="Tailwind" src="https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
	<a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-black" /></a>
	<img alt="Status" src="https://img.shields.io/badge/Status-WIP-yellow" />
  
</p>

—

## ⚙️ Tech Stack

- Backend: PHP Laravel (API)
- Frontend: React + Vite
- Styling: Tailwind CSS
- Database: MySQL
- Auth: Laravel Sanctum
- Version Control: Git + GitHub

—

## ✨ Features

- ✅ Create / Edit / Delete Blogs (planned)
- ❤️ Like & 💬 Comment System (planned)
- 👀 Public Readable UI (planned)
- 🎨 Custom Themes + Dark Mode (planned)
- 🧠 AI Blog Assistant (SEO & summaries) (planned)
- 📊 Analytics Dashboard (planned)
- 🔗 Collaborative Blogging (planned)
- 🔊 Voice Blog Mode (planned)
- 📱 PWA Support (Offline Mode) (planned)

—

## 🧩 Folder Structure

```
nextlevel-blog-app/
├── backend/   # Laravel API
├── frontend/  # React + Tailwind app (planned)
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── assets/
├── README.md
└── .gitignore
```

—

## 🧠 API Routes (Planned)

| Method | Endpoint                   | Description        |
| ------ | -------------------------- | ------------------ |
| GET    | `/api/posts`               | Get all blogs      |
| GET    | `/api/posts/{id}`          | Get single blog    |
| POST   | `/api/posts`               | Create new blog    |
| PUT    | `/api/posts/{id}`          | Update blog        |
| DELETE | `/api/posts/{id}`          | Delete blog        |
| POST   | `/api/posts/{id}/like`     | Like/unlike blog   |
| GET    | `/api/posts/{id}/comments` | Get comments       |
| POST   | `/api/posts/{id}/comments` | Add comment        |
| GET    | `/api/analytics`           | Get blog analytics |

—

## 🔧 Setup Guide

The commands below are Windows PowerShell friendly. Adjust for macOS/Linux as needed (for example, use `cp` instead of `copy`).

### 1) Prerequisites

- PHP 8.2+
- Composer
- Node.js 18+ and npm
- MySQL 8+ (or MariaDB)
- Git

### 2) Clone the repo

```powershell
git clone https://github.com/LAHI-RU/NextLevel-Blog-App.git
cd NextLevel-Blog-App
```

### 3) Backend setup (Laravel)

```powershell
cd backend
composer install
copy .env.example .env
php artisan key:generate

# Configure your database in .env, then run migrations
# Example .env settings:
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=nextlevel
# DB_USERNAME=root
# DB_PASSWORD=your_password

php artisan migrate

# Install and run Vite dev server for assets (Laravel + Vite)
npm install
```

Run the app in development:

- Option A: Run everything with Composer (uses concurrently)

```powershell
composer run dev
```

- Option B: Run separately

```powershell
php artisan serve
# in another terminal
npm run dev
```

Build assets for production:

```powershell
npm run build
```

### 4) Frontend setup (React + Vite) — planned

This repository will add a `frontend/` React app. Once present, typical steps will be:

```powershell
cd frontend
npm install
npm run dev
```

—

## 🧪 Testing (backend)

```powershell
cd backend
php artisan test
```

—

## 🗺️ Roadmap

- Implement blog CRUD endpoints and database schema
- Integrate Sanctum for API authentication
- Build React frontend with Tailwind (Dark Mode, theming)
- Comments, Likes, and Analytics
- AI assistant for SEO and summaries
- PWA and Offline mode

—

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request. For larger changes, start a discussion first to align on direction.

—

## 🧑‍💻 Author

**Lahiru** — Full‑stack Developer & Innovator ✨

- GitHub: https://github.com/LAHI-RU

—

## 📜 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
