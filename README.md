# Online Bus Reservation System 🚌

A web-based **Online Bus Reservation System** developed using **PHP CodeIgniter** and **MySQL**. This system allows customers to search bus schedules, book tickets, make payment confirmations, and manage reservations. Administrators can manage buses, routes, schedules, customers, and ticket bookings.

## 🚀 Features

### Customer Module

* Customer registration and login
* Search available bus schedules
* View bus routes and destinations
* Select seats
* Book bus tickets
* Upload payment confirmation
* View booking details
* Download ticket/QR code

### Admin Module

* Admin login
* Dashboard management
* Manage buses
* Manage destinations
* Manage schedules
* Manage bank payment details
* Manage customer accounts
* Verify payment confirmations
* Manage ticket records

## 🛠️ Technologies Used

* **Frontend**

  * HTML5
  * CSS3
  * JavaScript
  * Bootstrap

* **Backend**

  * PHP
  * CodeIgniter Framework

* **Database**

  * MySQL

* **Server**

  * XAMPP / Apache

## 📂 Project Structure

```
BusTicket-CI/
│
├── application/        # CodeIgniter application files
├── assets/             # CSS, JS, images, uploads
├── system/             # CodeIgniter core files
├── database/           # Database SQL file
├── index.php           # Application entry point
└── README.md
```

## ⚙️ Installation Guide

### 1. Install XAMPP

Download and install XAMPP.

Start:

* Apache
* MySQL

### 2. Clone Repository

```bash
git clone https://github.com/parvathy-coderX/online-bus-reservation-system.git
```

### 3. Move Project

Copy the project folder into:

```
C:\xampp\htdocs\
```

Example:

```
C:\xampp\htdocs\BusTicket-CI
```

### 4. Create Database

1. Open phpMyAdmin:

```
http://localhost/phpmyadmin
```

2. Create database:

```
busticketci
```

3. Import the SQL file provided in the project.

## 🔧 Database Configuration

Open:

```
application/config/database.php
```

Update your MySQL settings:

```php
$db['default'] = array(
    'hostname' => 'localhost',
    'username' => 'root',
    'password' => '',
    'database' => 'busticketci'
);
```

## ▶️ Run Project

Open browser:

```
http://localhost/BusTicket-CI/
```

## 🔐 Default Login

### Admin

```
Username: admin
Password: admin
```

(If password does not work, check the user data inside the database.)

## 📸 Screenshots

Add screenshots of:

* Home page
* Bus search
* Ticket booking
* Admin dashboard

## 📌 Future Improvements

* Online payment gateway integration
* Email/SMS booking confirmation
* Live bus tracking
* Mobile application support
* Improved security features

## 👨‍💻 Developer

**Parvathy-coderX**

GitHub:
https://github.com/parvathy-coderX

## 📄 License

This project is created for educational and development purposes.
