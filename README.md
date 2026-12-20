# 1v1 Online Game – Installation Guide

This guide explains how to set up and run the **1v1 Online Game** project locally.

## Prerequisites

Make sure the following tools are installed on your system:

- **PHP:** `^8.2`
- **Composer**
- **Node.js**
- **Git**

## 1. Clone the Repositories

The project consists of two separate repositories: Backend (API) and Frontend (App).

Clone both repositories:

```bash
git clone https://github.com/shayanshaban/1v1_onlinegame_app.git

git clone https://github.com/shayanshaban/1v1_onlinegame_api.git
```

## 2. Install Dependencies

### Frontend

Navigate to the frontend directory and install the required packages:

```bash
cd 1v1_onlinegame_app
npm install
```

### Backend

Navigate to the backend directory and install the PHP dependencies:

```bash
cd ../1v1_onlinegame_api
composer install
```

## 3. Configure Environment Variables

Both projects require their own `.env` configuration file.

### Frontend

```bash
cd ../1v1_onlinegame_app
cp .env.example .env
```

### Backend

```bash
cd ../1v1_onlinegame_api
cp .env.example .env
```

## 4. Start the Backend

Navigate to the backend directory:

```bash
cd 1v1_onlinegame_api
```

### Run Database Migrations and Seeders

Prepare the database by running:

```bash
php artisan migrate --seed
```

### Start Laravel Reverb

In the first terminal, start the Reverb server:

```bash
php artisan reverb:start
```

### Start Laravel Development Server

Open another terminal, navigate to the backend directory, and run:

```bash
php artisan serve
```

The backend API will now be available at:

```text
http://127.0.0.1:8000
```

## 5. Start the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd 1v1_onlinegame_app
```

Start the frontend development server:

```bash
npm run dev
```

## 6. Access the Application

Once both the backend and frontend servers are running, open your browser and visit:

**Frontend:**

```text
http://localhost:3000/
```

The application should now be accessible locally.

---

## Project Structure

After cloning both repositories, your directory structure should look like this:

```text
.
├── 1v1_onlinegame_app/    # Frontend Application
└── 1v1_onlinegame_api/   # Backend API
```
