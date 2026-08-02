# 🍽️ Party Menu Application

A high-performance, responsive food discovery web application built with **React 19**, **React Router v7**, **Tailwind CSS v4**, and **Vite**. The application features secure JWT authentication, structured search & multi-criteria filtering, custom animated dropdown selectors, rich dish detail views, and client-side recipe persistence with zero unnecessary re-renders.

![React](https://img.shields.io/badge/React-19-blue?logo=react)
![React Router](https://img.shields.io/badge/React_Router-v7-red?logo=reactrouter)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwindcss)
![Vite](https://img.shields.io/badge/Vite-v8-646CFF?logo=vite)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 🌐 Live Demo & Repository

### 🚀 Live Demo

https://party-menu-6uq3a8c35-varmatirumani18s-projects.vercel.app/signin

### 📦 GitHub Repository

https://github.com/varmatirumani18/Party-Menu-App

---

# 📑 Table of Contents

- Overview
- Key Features
- UI Enhancement
- Tech Stack
- Performance Optimizations
- Folder Structure
- Installation Guide
- Test Credentials
- Deployment Guide
- Contributor

---

# 📖 Overview

The **Party Menu Application** is a modern food discovery and recipe management platform designed for event planners, hosts, and food enthusiasts.

The application allows users to securely authenticate, browse party dishes, filter recipes using multiple criteria, inspect complete dish details, and bookmark their favorite recipes for future access.

## 🎯 Core Objectives

### 🔐 Secure Authentication

- JWT-based authentication
- Client-side token management
- Protected routes

### 🍽️ Intelligent Food Discovery

- Browse party menu
- Search recipes instantly
- Filter by category
- Filter by dietary preference

### ❤️ Persistent Saved Recipes

- Save favourite recipes
- Stored inside Local Storage
- Available across browser sessions

### 🎨 Modern User Experience

- Dark luxury interface
- Fully responsive
- Smooth animations
- Custom UI components

---

# 🔄 Application Flow

```text
                 User
                   │
                   ▼
          ┌─────────────────┐
          │   Sign In Page  │
          └────────┬────────┘
                   │
          Invalid  │ Valid Login
      Credentials  │
                   ▼
        ┌────────────────────┐
        │ Protected Menu     │
        └──────┬─────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
 Food Details      Saved Recipes
```

---

# ✨ Key Features

## 🔐 Authentication

- JWT Authentication
- Axios API Integration
- Protected Routes
- Logout Support
- Persistent Login
- Global Error Handling

### Form Validation

- React Hook Form
- Zod Validation
- Email Validation
- Password Validation
- Instant Error Feedback

### Password Toggle

- Show Password
- Hide Password
- Accessible Toggle Icon

---

## 🔍 Search & Filtering

### Search

- Instant Search
- Case-insensitive
- Real-time Results

### Category Filter

- All
- Starter
- Main Course
- Side Dish
- Dessert

### Dietary Filter

- All
- Veg
- Non-Veg

### Additional Features

- Live Result Counter
- Empty State UI
- Reset Suggestions

---

## 📖 Food Details Page

Each recipe contains:

- Hero Image
- Category Badge
- Veg / Non-Veg Badge
- Party Serving Size
- Complete Description
- Ingredients List
- Save Recipe Button

---

## ❤️ Saved Recipes

Users can

- Save Recipes
- Remove Recipes
- Persistent Local Storage
- Empty State Screen
- Real-time Badge Counter

---

## 🚫 404 Page

Unknown URLs automatically display a custom **Not Found** page with navigation back to:

- Login
- Menu

---

# 🎨 UI Enhancement

Instead of using a normal HTML `<select>`, this application implements a custom animated dropdown component.

## Advantages

✅ Dark Theme

✅ Glassmorphism

✅ Smooth Animation

✅ Keyboard Accessible

✅ Outside Click Detection

✅ Mobile Responsive

Example:

```jsx
<Select
  value={category}
  onChange={onCategoryChange}
  options={categoryOptions}
  placeholder="Category"
/>
```

---

# 🛠️ Tech Stack

## Frontend

- React 19
- React Router DOM v7
- Vite 8
- Tailwind CSS v4

---

## Forms

- React Hook Form
- Zod
- @hookform/resolvers

---

## Networking

- Axios

---

## State Management

- React Context API

---

## Icons

- Lucide React

---

## Utilities

- clsx
- tailwind-merge

---

# ⚡ Performance Optimizations

The application is optimized to reduce unnecessary rendering while maintaining excellent responsiveness.

| Technique | Purpose |
|-----------|----------|
| React.memo | Prevent unnecessary component re-rendering |
| useCallback | Stable event handler references |
| useMemo | Cache expensive filtering operations |
| Atomic State | Reduce state propagation |
| useDeferredValue | Smooth search performance |

---

## 1️⃣ React.memo

The following components are memoized:

- Header
- FilterBar
- MenuItemCard
- FoodDetailHeader

This ensures UI updates only when required.

---

## 2️⃣ useCallback

All event handlers are memoized.

Example:

```jsx
const handleCardClick = useCallback((id) => {
  navigate(`/menu/${id}`);
}, [navigate]);
```

---

## 3️⃣ useMemo

Used for:

- Menu filtering
- Context values
- Expensive computations

---

## 4️⃣ Atomic State Management

Application state is separated into:

- Authentication
- Saved Recipes
- Menu Filters

This prevents unnecessary renders across unrelated components.

---

## 5️⃣ useDeferredValue

Improves search responsiveness when filtering large datasets.

---
---

# 📁 Folder Structure

```text
Party-Menu-App/
├── public/
│   ├── food_icon.png
│   └── vite.svg
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── common/
│   │   │   ├── MenuItemCard.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   │
│   │   ├── foodDetails/
│   │   │   ├── FoodDetailHeader.jsx
│   │   │   └── IngredientsSection.jsx
│   │   │
│   │   ├── layout/
│   │   │   ├── FilterBar.jsx
│   │   │   └── Header.jsx
│   │   │
│   │   └── ui/
│   │       └── Select.jsx
│   │
│   ├── config/
│   │   ├── axios.js
│   │   └── storage.js
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── SavedRecipesContext.jsx
│   │
│   ├── data/
│   │   └── MenuItems.js
│   │
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── usePasswordToggle.js
│   │   └── useSavedRecipes.js
│   │
│   ├── pages/
│   │   ├── FoodDetailsPage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── MenuPage.jsx
│   │   ├── NotFoundPage.jsx
│   │   └── SavedRecipesPage.jsx
│   │
│   ├── services/
│   │   └── authService.js
│   │
│   ├── utils/
│   │   ├── cn.js
│   │   └── menuUtils.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .env
├── .gitignore
├── package.json
├── vite.config.js
├── vercel.json
└── README.md
```

---

# ⚙️ Installation Guide

## Prerequisites

- Node.js **v18 or higher**
- npm **v9 or higher**

---

## 1. Clone the Repository

```bash
git clone https://github.com/varmatirumani18/Party-Menu-App.git
cd Party-Menu-App
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Configure Environment Variables

Create a **.env** file in the project root.

```env
VITE_BASE_URL=https://serverless-api-teal.vercel.app/api
```

---

## 4. Start Development Server

```bash
npm run dev
```

Open

```
http://localhost:5173
```

---

# 📜 Available Scripts

| Command | Description |
|----------|-------------|
| npm run dev | Starts development server |
| npm run build | Builds production application |
| npm run preview | Preview production build |
| npm run lint | Run ESLint |
| npm run lint:fix | Automatically fix lint issues |
| npm run format | Format code using Prettier |
| npm run format:check | Check formatting |

---

# 🔐 Authentication API

### Endpoint

```
POST https://serverless-api-teal.vercel.app/api/auth/signin
```

---

## Test Credentials

| Field | Value |
|--------|-------|
| Email | admin@example.com |
| Password | admin123 |

---

## Sample Request

```json
{
  "email": "admin@example.com",
  "password": "admin123"
}
```

---

# 💾 Local Storage Keys

| Key | Description |
|------|-------------|
| party_menu_token | JWT Token |
| party_menu_user | Logged-in User |
| party_menu_saved_recipes | Saved Recipes |

---

# 🌍 Environment Variables

Create a `.env` file in the project root.

```env
VITE_BASE_URL=https://serverless-api-teal.vercel.app/api
```

---

# 🚀 Deployment

## Deploy on Vercel

### Step 1

Push the project to GitHub.

```bash
git add .
git commit -m "Ready for deployment"
git push
```

---

### Step 2

Import the repository into **Vercel**.

Repository

```
Party-Menu-App
```

---

### Step 3

Add Environment Variable

| Name | Value |
|------|-------|
| VITE_BASE_URL | https://serverless-api-teal.vercel.app/api |

---

### Step 4

Framework

```
Vite
```

Build Command

```
npm run build
```

Output Directory

```
dist
```

---

### Step 5

Deploy

After deployment your application will be available at

```
https://party-menu-6uq3a8c35-varmatirumani18s-projects.vercel.app/signin
```

---

# 📸 Screenshots

> You can enhance this README by adding screenshots.

Example:

```md
## Login Page

![Login](screenshots/login.png)

## Menu

![Menu](screenshots/menu.png)

## Food Details

![Details](screenshots/details.png)
```

---

# 🏗️ Future Improvements

- User Registration
- Profile Management
- Dark / Light Theme Toggle
- Backend Database Integration
- Admin Dashboard
- Food Ratings
- Reviews
- Shopping Cart
- Online Ordering
- Payment Gateway Integration
- AI-Based Food Recommendations

---

# 🛠️ Built With

- React 19
- React Router DOM v7
- Tailwind CSS v4
- Vite 8
- Axios
- React Hook Form
- Zod
- React Context API
- Lucide React

---

# 👨‍💻 Author

## **Varma Tirumani**

### GitHub

https://github.com/varmatirumani18

### Repository

https://github.com/varmatirumani18/Party-Menu-App

### Live Demo

https://party-menu-6uq3a8c35-varmatirumani18s-projects.vercel.app/signin

---

# ⭐ If you like this project

Please consider giving it a ⭐ on GitHub.

It motivates me to build and share more open-source projects.

---

## 📄 License

This project is licensed under the **MIT License**.

---

<div align="center">

### 🍽️ Thank you for visiting the Party Menu Application!

Built with ❤️ using **React**, **Vite**, and **Tailwind CSS**

</div>
