# 🏛️ Lecture Hall Booking System

An interactive web-based booking system designed to manage and view lecture hall availability in real time. The platform features two distinct login portals—one for **Teachers/Admins** to manage and update hall schedules, and one for **Students** to view available lecture halls.

Developed during a **Hackathon** 🏆

---

## 🏆 Hackathon Context

> **Note:** This project was conceptualized and prototyped during a hackathon to solve scheduling conflicts and streamline communication between faculty and students regarding room availability.

---

## ✨ Key Features

* **👨‍🏫 Teacher Portal (`admin2.html`, `admin1.js`):** 
  * Authenticated access for faculty and administrators.
  * Capability to create, update, and manage lecture hall availability and timings.
* **🎓 Student Portal (`user.html`):** 
  * Real-time view of updated lecture hall schedules and availability.
  * Simple, user-friendly interface for quick navigation.
* **🔑 Registration & Authentication (`register.html`, `register.js`):** 
  * User onboarding system with client-side form validation.
* **🎨 Custom Responsive Styling (`STYLE.css`, `admin.css`):** 
  * Distinct styling tailored separately for student and administrative dashboards.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Architecture:** Multi-Page Web Application

---

## 📂 Project Structure

```text
/
├── STYLE.css        # Core stylesheet for main application and student views
├── admin.css        # Custom styles for the teacher/admin dashboard
├── admin1.js        # JavaScript logic for teacher portal actions
├── admin2.html      # Teacher / Admin management interface
├── index.html       # Main landing page & portal selection
├── register.html    # User registration / signup page
├── register.js      # Client-side validation for signup
└── user.html        # Student view interface
