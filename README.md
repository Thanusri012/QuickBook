# ⚡ QuickBook

> **Book trusted local services — instantly & effortlessly**

QuickBook is a full-stack MERN application that allows users to discover and book local services across categories like Hospital, Salon, Beauty, Fitness, and Home Services — all in one place.

---

## ✨ Features

- 🔐 **User Authentication** — Secure Register & Login with JWT + HTTP-only cookies
- 🔒 **Password Security** — Passwords hashed using bcryptjs
- 🛡️ **Protected Routes** — Only logged-in users can access bookings
- 🏥 **Service Categories** — Hospital, Salon, Beauty Parlour, Fitness, Home Services
- 🏪 **Browse Shops** — View shops by category and location
- 📅 **Book Services** — Select date, time, and service to confirm a booking
- 📋 **My Bookings** — View all bookings with Confirmed/Cancelled status
- ❌ **Cancel Booking** — Cancel with confirmation popup
- 🗑️ **Delete Booking** — Remove bookings from history
- 🔍 **Filter Bookings** — Filter by All, Confirmed, or Cancelled
- 🚪 **Logout** — Secure session logout

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| React 18 | UI Framework |
| Vite | Build Tool |
| React Router DOM v6 | Client-side Routing |
| CSS | Styling |

### Backend
| Technology | Purpose |
|------------|---------|
| Node.js | Runtime |
| Express.js | Web Framework |
| MongoDB | Database |
| Mongoose | ODM |
| JWT | Authentication |
| bcryptjs | Password Hashing |
| cookie-parser | Cookie Management |
| CORS | Cross-Origin Requests |

---

## 📁 Project Structure

```
QuickBook/
├── src/                        # React Frontend
│   ├── pages/
│   │   ├── Home.jsx            # Landing page
│   │   ├── Login.jsx           # Login page
│   │   ├── Signup.jsx          # Register page
│   │   ├── Services.jsx        # Service categories
│   │   ├── Shops.jsx           # Shops listing
│   │   ├── CategoryServices.jsx # Services by category
│   │   └── Bookings.jsx        # My bookings page
│   ├── components/
│   │   └── ProtectedRoute.jsx  # Auth guard
│   └── assets/                 # Images
│
├── backend/                    # Node.js Backend
│   ├── models/
│   │   ├── User.js             # User schema
│   │   ├── Booking.js          # Booking schema
│   │   └── Shop.js             # Shop schema
│   ├── routes/
│   │   ├── auth.js             # Register, Login, Logout
│   │   ├── bookings.js         # CRUD bookings
│   │   └── shops.js            # Get shops
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT verification
│   ├── seed.js                 # Database seeder
│   └── server.js               # Express server
│
├── index.html
├── vite.config.js
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js installed
- MongoDB Atlas account (or local MongoDB)

### 1. Clone the repository

```bash
git clone https://github.com/Thanusri012/QuickBook.git
cd QuickBook
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

Seed the database with sample shops:

```bash
node seed.js
```

Start the backend server:

```bash
npm start
```

Backend runs on: `http://localhost:5000`

### 3. Setup Frontend

Open a new terminal in the root folder:

```bash
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

---

## 🔗 API Endpoints

### Auth Routes
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/logout` | Logout user |
| GET | `/api/auth/me` | Get current user |

### Booking Routes
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/bookings` | Get user bookings |
| POST | `/api/bookings` | Create booking |
| PATCH | `/api/bookings/:id` | Cancel booking |
| DELETE | `/api/bookings/:id` | Delete booking |

### Shop Routes
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/shops` | Get all shops |
| GET | `/api/shops/:category` | Get shops by category |

---

## 📸 Preview

> *(Add screenshots of your app here)*

---

## 👩‍💻 Author

**Giri Thanusri** — [github.com/Thanusri012](https://github.com/Thanusri012)

---

## 📄 License

This project is open source and free to use.

