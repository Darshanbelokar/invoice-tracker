# ⚡ InvoiceAI - Smart Invoice Tracker & Management Platform

InvoiceAI is a modern, full-stack web application designed to help freelancers and small businesses generate invoices, manage clients, track payments, and analyze financial performance with ease. Built with **React**, **Tailwind CSS v4**, **Node.js**, **Express**, and **MongoDB**.

---

## ✨ Features

- 📊 **Interactive Dashboard:** Real-time revenue analytics, recent invoice activity, and financial KPIs.
- 📜 **Invoice Management:** Create, edit, preview, delete, and mark invoices as paid.
- 📄 **PDF Generation & Export:** Download invoices as clean PDF documents.
- ✉️ **Email Notifications:** Send invoices and payment reminders directly to clients via email.
- 👥 **Client Directory:** Manage company profiles, contact info, and track total billing history per client.
- 💳 **Payment & Volume Tracking:** Visual bar charts for monthly payment volume and status breakdowns.
- 📈 **Analytics & Insights:** YTD revenue trends, collection rates, AR tracking, and top client revenue percentages.
- 🌙 **Light & Dark Mode:** Full UI theme switching with persistent user preference.
- 🔐 **Authentication:** JWT-based user register/login with protected routes.

---

## 🛠️ Tech Stack

### **Frontend**
- **Framework:** React.js (Vite)
- **Styling:** Tailwind CSS v4
- **Animations:** Framer Motion
- **Icons:** Lucide React
- **Routing:** React Router v6

### **Backend**
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB (via Mongoose)
- **Authentication:** JSON Web Tokens (JWT) & bcrypt
- **PDF & Mail:** PDFKit & Nodemailer

---

## 📁 Project Structure

```text
InvoiceAI/
├── client/                 # React Frontend (Vite)
│   ├── src/
│   │   ├── components/    # Reusable UI components (StatCard, Modal, Table, etc.)
│   │   ├── context/       # Global AppContext & State Management
│   │   ├── layouts/       # Sidebar & Dashboard Layout wrappers
│   │   ├── pages/         # Dashboard, Invoices, Clients, Payments, Analytics, Login
│   │   ├── routes/        # AppRoutes & Auth Guards
│   │   ├── services/      # Axios/Fetch API service helpers
│   │   └── utils/         # Helper functions (Formatting currency, dates, badges)
│   └── vite.config.js
│
└── server/                 # Express Backend API
    ├── controllers/       # Invoice, Client, Payment, User controllers
    ├── middleware/        # JWT Authentication & error handlers
    ├── models/            # Mongoose Schemas (User, Invoice, Client, Payment)
    ├── routes/            # API Endpoints
    └── server.js          # App entry point

## Deployment troubleshooting

The backend reads its MongoDB connection string from the `MONGO_URI` environment variable (not `MONGODB_URI`). Configure the variable in the backend service's environment settings (for example, in Render); its value must be only the connection string, starting with `mongodb://` or `mongodb+srv://`—do not include `MONGO_URI=` or quotes. Do not commit the connection string to the repository.

For the frontend deployed on Vercel, set the `VITE_API_URL` environment variable to the backend's public URL ending in `/api` (for example, `https://your-backend.onrender.com/api`), then redeploy the frontend. The frontend uses `http://localhost:5000/api` only as its local-development fallback. Ensure the backend's `CLIENT_URL` is set to the frontend's public URL so it accepts browser requests.

If startup fails with `MongoServerError: bad auth : authentication failed`:

1. In MongoDB Atlas, verify or reset the database user's password under **Database Access**. This must be a database user, not your Atlas account password.
2. Copy the connection string for your cluster and use that database user's username and password in `MONGO_URI`.
3. If the username or password contains reserved URL characters (such as `@`, `:`, `/`, `?`, or `#`), percent-encode them in the URI.
4. Save the updated environment variable in Render and restart or redeploy the backend.

If startup fails with `MongoParseError: Invalid scheme`, verify the Render variable is named `MONGO_URI` and its value begins directly with `mongodb://` or `mongodb+srv://`.

Do not post the connection string in logs or support requests. A bad-auth response indicates Atlas rejected the supplied credentials; network access-list problems typically produce a connection or timeout error instead.
