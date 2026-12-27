# 🏥 Health Clinic Appointment Management System (HCAMS)

## 📋 Project Overview

The **Health Clinic Appointment Management System (HCAMS)** is a full-stack web application . This system supports both administrative and patient-facing functionality to improve the efficiency and usability of clinical appointment scheduling.

HCAMS is tailored to the requirements of the fictional **City Health Clinic**, aiming to solve real-world problems such as appointment clashes, inefficient record keeping, and lack of centralized digital systems.


## 🎯 Key Objectives

- Enable patients to book, reschedule, or cancel appointments via a user-friendly interface.
- Provide clinic staff with a robust admin dashboard.
- Ensure data integrity, scalability, and responsiveness using MongoDB and modern web tools.

---

## ⚙️ Technology Stack

| Layer        | Technology            |
|--------------|------------------------|
| Frontend     | Nextjs (react) |
| Backend      | Django, PyMongo (MongoDB driver) |
| Database     | MongoDB Atlas |
| Package Mgmt | npm, pip |
| Deployment   | Local (development-ready) |


---

## 🧠 System Architecture

The system follows a **modular MVC architecture**:

- **Frontend**: A responsive SPA (Single Page Application) built using React.js.
- **Backend**: RESTful API developed with Django, interfacing MongoDB through PyMongo.
- **Database**: MongoDB NoSQL structure using embedded and referenced documents for scalability and performance.

---

## 🧩 Features

### Patients
- Create, read, update, delete (CRUD) patient records
- View and edit personal medical information
- Book and cancel appointments

### Doctors
- View and manage schedule availability
- Assign specialization and roles
- Access patient appointments

### Appointments
- Time-slot booking with conflict resolution checks
- Automatic linking of patient and doctor records
- Real-time updates via frontend interface





