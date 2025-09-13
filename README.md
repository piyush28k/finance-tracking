# 💰 Finance Tracker App

A simple full-stack Finance Tracker application built with **MERN stack (MongoDB, Express, React, Node.js)**.  
Users can add, edit, delete, and view transactions such as incomes and expenses.  

---

## 🚀 Features
- Add income/expense transactions
- Edit or delete existing transactions
- View all transactions in a list
- Categorize transactions with title, amount, date, and category
- REST API for managing data

---

## 🛠️ Tech Stack
- **Frontend:** React, React Router, Tailwind
- **Backend:** Node.js, Express.js, MongoDB (Mongoose)
- **Tools:** Git, Netlify (Frontend Deploy), Render (Backend Deploy)

---

## 📂 Project Structure
finance-tracking/
│── backend/
│ ├── server.js
│ ├── models/Transaction.js
│ ├── routes/transaction.js
│ └── .env
│
│── frontend/
│ ├── src/
│ │ ├── pages/
│ │ │ ├── Home.jsx
│ │ │ ├── Add.jsx
│ │ │ ├── Edit.jsx
│ │ │ └── Delete.jsx
│ │ ├── components/
│ │ │ └── TransactionForm.jsx
│ │ ├── App.jsx
│ │ └── main.jsx
│ └── package.json



---

## ⚙️ Installation & Setup

1️⃣ Clone the Repository
  git clone https://github.com/piyush28k/finance-tracking.git
  cd finance-tracking

2️⃣ Setup Backend
  cd backend
  npm install
  
  Create a .env file:
  PORT=5000
  MONGO_URI=your-mongodb-connection-string
  
  Run backend:
  npm run dev

3️⃣ Setup Frontend
  cd ../frontend
  npm install
  npm start

| Method | Endpoint                | Description            |
| ------ | ----------------------- | ---------------------- |
| GET    | `/api/transactions`     | Get all transactions   |
| GET    | `/api/transactions/:id` | Get single transaction |
| POST   | `/api/transactions`     | Create transaction     |
| PUT    | `/api/transactions/:id` | Update transaction     |
| DELETE | `/api/transactions/:id` | Delete transaction     |
