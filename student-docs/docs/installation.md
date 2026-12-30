---
sidebar_position: 2
title: Installation
---

This guide explains how to run the project on your computer.

## Requirements

| Software | Version         |
|----------|-----------------|
| Node.js  | 20 or above     |
| MongoDB  | 7 or above      |
| Git      | Any recent one  |

## Step 1: Clone the repository

```bash
git clone https://github.com/your-username/student-management.git
cd student-management
```

## Step 2: Install dependencies

```bash
npm install
```

## Step 3: Configure environment variables

Create a file named `.env` in the project root:

```bash
PORT=5000
MONGO_URI=mongodb://localhost:27017/student_db
JWT_SECRET=replace_with_a_long_random_value
```

:::warning
Never upload the `.env` file to GitHub. It contains private information.
:::

## Step 4: Start the application

```bash
npm start
```

The application will run at `http://localhost:5000`.

## Common problems

- **Port already in use:** change the `PORT` value in `.env`.
- **Database connection failed:** check that MongoDB is running.
- **Module not found:** run `npm install` again.