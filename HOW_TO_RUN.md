# How to Run the School Management System - Simple Guide

## What You Need
- ✅ Node.js (you have it installed!)

## Step-by-Step Instructions

### Step 1: Open the Project Folder
- Make sure you're in the `c:\system` folder (where all the files are)

### Step 2: Install All Dependencies (Already Done!)
- This was already completed when you ran `npm run install:all`
- You don't need to do this again unless you delete the `node_modules` folders

### Step 3: Create Environment File
- Go to the `server` folder
- Copy `env.example` and rename it to `.env`
- Or just create a file called `.env` in the `server` folder with this content:
  ```
  PORT=5000
  JWT_SECRET=my-secret-key-12345
  ```

### Step 4: Start the Application
- Open a terminal/command prompt in the `c:\system` folder
- Run this command:
  ```
  npm run dev
  ```

### Step 5: Open in Browser
- Wait for both servers to start (you'll see messages in the terminal)
- Open your web browser
- Go to: **http://localhost:3000**
- You should see the login page!

## What Happens When You Run `npm run dev`?

1. **Backend Server** starts on http://localhost:5000
   - This handles all the data and API requests
   
2. **Frontend Server** starts on http://localhost:3000
   - This is the website you see in your browser

Both run at the same time automatically!

## First Time Using the App

1. On the login page, click "Register" to create a new account
2. Fill in:
   - First Name
   - Last Name
   - Role (choose: Admin, Teacher, Student, or Parent)
   - Email
   - Password
3. Click "Register"
4. You'll be automatically logged in and see the dashboard!

## To Stop the Application

- Press `Ctrl + C` in the terminal where it's running
- This stops both servers

## Troubleshooting

**If you get an error about missing dependencies:**
- Run: `npm run install:all` again

**If port 3000 or 5000 is already in use:**
- Close other applications using those ports
- Or change the ports in the config files

**If the database doesn't work:**
- The database file will be created automatically in `server/data/school.db`
- Make sure the `server/data` folder exists (it should already)
