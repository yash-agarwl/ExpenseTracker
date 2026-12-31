# Expense Tracker

A full-stack web application for managing personal finances by tracking income and expenses, viewing transaction history, and monitoring financial activity through interactive charts.

## Features

- User registration and login
- Personal finance dashboard
- Add, view, and delete income records
- Add, view, and delete expense records
- Interactive charts and financial summaries
- Recent transaction history
- Export income and expense records to Excel
- Profile image upload

## Screenshots
![alt text](screenshots/dashboard.png)
![alt text](screenshots/income.png)
![alt text](screenshots/expense.png)
### Dashboard
![Dashboard](screenshots/dashboard.png)

### Income Management
![Income](screenshots/income.png)

### Expense Management
![Expenses](screenshots/expense.png)

## Technology Stack

**Frontend**
- React.js
- JavaScript
- Vite
- CSS
- Axios
- Recharts

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcrypt
- Multer

## Project Structure

```text
ExpenseTracker/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── frontend/
│   └── expense-tracker/
│       ├── public/
│       └── src/
│           ├── components/
│           ├── contexts/
│           ├── hooks/
│           ├── pages/
│           └── utils/
│
└── README.md
```

## Local Setup

1. Clone this repository.
2. Install backend dependencies using `npm install` inside the backend directory.
3. Configure your MongoDB connection and other required environment variables in `backend/.env`.
4. Start the backend using `npm start`.
5. Install frontend dependencies inside `frontend/expense-tracker` using `npm install`.
6. Start the frontend using `npm run dev`.

## Author

**Yash Agarwal**

[GitHub Profile](https://github.com/yash-agarwl)
