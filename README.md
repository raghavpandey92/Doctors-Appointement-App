# 🩺 Prescripto – Doctor Appointment Booking App

A full-stack doctor appointment booking platform built with the MERN stack, enabling patients to browse doctors, book appointments, and manage their schedules in real time.

---

## 🚀 Features

- 🔐 Secure JWT-based authentication for patients and doctors
- 📅 Real-time appointment slot management (prevents double-booking)
- 👨‍⚕️ Doctor listing with specialization and availability
- 🔄 REST APIs connecting frontend and backend
- 📱 Responsive UI for booking and managing appointments

---

## 🛠️ Tech Stack

**Frontend:** React.js
**Backend:** Node.js, Express.js
**Database:** MongoDB
**Auth:** JWT (JSON Web Tokens)

---

## 📂 Project Structure

```
Doctors-Appointment-App/
│── backend/     # Express server, REST APIs, MongoDB models, JWT auth
│── frontend/    # React application, UI components, booking flow
```

---

## ⚙️ How It Works

1. Patient signs up / logs in (JWT-secured)
2. Patient browses available doctors and time slots
3. Booking request hits the backend API, which checks slot availability
4. Appointment is confirmed and stored in MongoDB
5. Doctor and patient can view upcoming appointments from their dashboards

---

## 🧑‍💻 How to Run Locally

**Backend:**
```bash
cd backend
npm install
npm start
```

**Frontend:**
```bash
cd frontend
npm install
npm start
```

Make sure to set up your own `.env` file for MongoDB connection string and JWT secret before running the backend.

---

## 📈 Future Improvements

- 💳 Payment gateway integration
- 📧 Email/SMS appointment reminders
- ⭐ Doctor ratings and reviews
- 📊 Admin dashboard with analytics

---

## 🙌 Author

**Adarsh Pandey**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
