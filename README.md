# Flight Booking App (MERN Stack)

A full-stack Flight Booking Application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js). This application allows users to search for flights, book tickets, manage bookings, and provides an admin panel for managing flights and users.

## 🚀 Features

### 👤 User Features

* User Registration & Login
* JWT Authentication
* Search Flights
* Book Flights
* View Booking History
* Cancel Bookings
* Responsive UI

### 🛠️ Admin Features

* Add New Flights
* Edit Flight Details
* Delete Flights
* View All Users
* View All Bookings

---

## 🏗️ Tech Stack

### Frontend

* React.js
* Axios
* React Router DOM
* CSS / Bootstrap / Tailwind CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication

---

## 📂 Project Structure

```bash
Flight-Booking-App/
│
├── client/             # React Frontend
│   ├── src/
│   └── public/
│
├── server/             # Node Backend
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   └── index.js
│
├── package.json
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/flight-booking-app.git
```

### 2️⃣ Install Dependencies

#### Frontend

```bash
cd client
npm install
```

#### Backend

```bash
cd server
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the `server` folder and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
```

---

## ▶️ Run the Application

### Start Backend

```bash
cd server
npm start
```

### Start Frontend

```bash
cd client
npm start
```

---

## 🌐 API Endpoints

### Authentication

* `POST /register`
* `POST /login`

### Flights

* `GET /flights`
* `POST /addFlight`
* `PUT /updateFlight/:id`
* `DELETE /deleteFlight/:id`

### Bookings

* `POST /bookFlight`
* `GET /bookings`

---

## 🐞 Common Issues

### Search Button Not Showing Flights

Make sure:

* Backend server is running
* MongoDB is connected
* Flights collection contains data
* API routes are correct
* Frontend API URL matches backend port

Example:

```js
axios.get("http://localhost:5000/flights")
```

---

## 📌 Future Enhancements

* Payment Gateway Integration
* Email Notifications
* Seat Selection
* Real-time Flight Tracking
* Mobile Application
