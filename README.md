
# 📝 Diya's Task Manager

> A modern, full-stack Task Management System built with **Next.js 16**, **Prisma**, and **Tailwind CSS**.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

## 🚀 Overview

**Diya's Task Manager** is a comprehensive solution for personal and team productivity. It offers a seamless experience for tracking tasks, managing teams, and visualizing progress through various views like Kanban boards and Calendars.

## ✨ Features

- **🔐 Secure Authentication**
  - User registration and login.
  - JWT-based session management.
  - Role-based access control (User & Manager).

- **📋 Advanced Task Management**
  - Create, read, update, and delete tasks.
  - Set priorities (Low, Medium, High).
  - Track status (Pending, In Progress, Completed).
  - Due date assignment.

- **📊 Multiple Views**
  - **Dashboard**: Overview of your productivity.
  - **Kanban Board**: Drag-and-drop workflow management.
  - **Calendar**: Visual timeline of due dates.
  - **Analytics**: Data-driven insights into task completion.

- **👥 Team Collaboration**
  - Manage team members.
  - Collaborative environment for Managers and Users.

- **🎨 Modern UI/UX**
  - Fully responsive design using **Tailwind CSS v4**.
  - Dark/Light mode support.

## 🛠️ Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, Tailwind CSS.
- **Backend**: Next.js API Routes (Serverless).
- **Database**: MySQL, Prisma ORM.
- **Auth**: Custom Auth with JWT & Bcrypt.
- **Language**: TypeScript.

## ⚙️ Getting Started

Follow these steps to set up the project locally.

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [MySQL](https://www.mysql.com/) installed and running.

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/your-username/diyas-task.git
    cd diyas-task
    ```

2.  **Install dependencies**
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Environment Setup**
    Create a `.env` file in the root directory and configure your environment variables:
    ```env
    DATABASE_URL="mysql://USER:PASSWORD@HOST:PORT/DATABASE"
    JWT_SECRET="your-super-secret-key"
    ```

4.  **Database Migration**
    Push the schema to your MySQL database:
    ```bash
    npx prisma db push
    ```

5.  **Run the application**
    ```bash
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📂 Project Structure

```bash
src/
├── app/                  # App Router pages and API routes
│   ├── api/              # Backend API endponts (auth, tasks, users)
│   ├── analytics/        # Analytics page
│   ├── calendar/         # Calendar view
│   ├── dashboard/        # Main user dashboard
│   ├── kanban/           # Kanban board
│   ├── profile/          # User profile settings
│   └── ...
├── components/           # Reusable UI components (Navbar, Sidebar, etc.)
├── contexts/             # React Contexts (Auth, Theme)
├── lib/                  # Utilities and configurations (Prisma client, Auth helpes)
└── ...
prisma/
└── schema.prisma         # Database schema definition
```

## 🗄️ Database Schema

The project uses a relational model with the following main entities:

- **User**: Handles authentication and roles (`USER`, `MANAGER`).
- **Task**: The core unit of work, linked to users with properties like `status`, `priority`, and `dueDate`.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1.  Fork the project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📄 License

This project is licensed under the MIT License.
