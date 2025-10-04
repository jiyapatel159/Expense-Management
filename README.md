💼 Expense Management System

An all-in-one web-based platform to help organizations track and manage employee expenses. Built for [Hackathon Name or Event], this app supports admin logins, user registrations, expense submissions, and detailed expense analysis for companies.

🚀 Features

👤 Admin & Employee Authentication (JWT-based)

🏢 Company-based multi-tenant structure

📥 Expense submission with categories & status

📊 Admin dashboard to manage users & approve expenses

🔐 Secure login and session management

📁 REST API integration with MongoDB

📁 Project Structure
Expense-Management/
├── backend/
│   ├── models/         # Mongoose schemas (User, Expense)
│   ├── routes/         # Express routes (auth, expenses, admin)
│   ├── server.js       # Express server entry
│   └── .env            # Environment variables
│
├── frontend/
│   ├── login.html      # Login page
│   ├── admin.html      # Admin dashboard (view/add users, expenses)
│   └── js/             # JS files (fetch, auth, form handlers)
│
├── README.md
├── package.json
└── .gitignore

🔧 Tech Stack
Frontend	Backend	Database	Auth
HTML, CSS, JS	Node.js, Express	MongoDB Atlas	JWT, bcrypt
🛠️ Setup Instructions
1. Clone the repository
git clone https://github.com/your-username/expense-management.git
cd expense-management

2. Setup Backend

Install dependencies:

cd backend
npm install


Create a .env file:

MONGO_URI=your_encoded_connection_string
JWT_SECRET=yourSecretKey
PORT=5000


Start the server:

node server.js


Backend will run on http://localhost:5000
.

3. Open Frontend

Simply open login.html and admin.html using Live Server or any browser.

To use APIs, the frontend pages should send fetch() requests to:

POST /api/auth/login

POST /api/auth/signup

GET/POST /api/expenses

etc.

(Refer to backend/routes/ for available endpoints.)

📌 API Endpoints Overview
Route	Method	Description
/api/auth/signup	POST	Register admin user/company
/api/auth/login	POST	Login and get JWT token
/api/users/	GET	Get list of users (admin)
/api/expenses/	POST	Submit a new expense
/api/expenses/	GET	Get all expenses (admin/user)
/api/expenses/:id	PATCH	Approve/reject expense
👥 Roles

Admin:

Registers company and adds employees

Views and approves expenses

Employee:

Submits expenses

Views status of submissions

💡 Future Improvements

Add file upload for receipts (Multer, Cloudinary)

Filter expenses by month/category

Export reports (PDF/Excel)

Mobile-responsive UI

📸 Screenshots (Optional)

Add screenshots/gifs here showing login, dashboard, and expense flow.

🙌 Acknowledgments

MongoDB Atlas for cloud DB

Dotenv for secret management

JWT & bcrypt for secure auth

[Hackathon Organizer] for the opportunity
