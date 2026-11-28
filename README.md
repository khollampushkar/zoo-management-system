# 🦁 Zoo Management System (ZMS)

### An Online Zoo Safari & Management Platform

A web-based Zoo Management System developed using **PHP and MySQL** to support zoo administration, animal information management, and day-to-day zoo operations.

---

## 📌 About The Project

The Zoo Management System (ZMS) is designed to provide a centralized platform for managing important zoo activities. It aims to simplify administrative tasks, organize animal records, and improve the efficiency of zoo operations.

The system focuses on animal information, enclosure management, expense tracking, and administrative operations through a user-friendly web interface.

## ✨ Key Features

- **Admin Authentication:** Secure administrative login.
- **Animal Management:** Maintain animal profiles, identification, species, and related information.
- **Enclosure Management:** Organize animal enclosure assignments and information.
- **Expense Tracking:** Manage zoo-related expenses, including ticket costs.
- **Administrative Dashboard:** Access the system through an organized administration interface.

## 🎯 Project Objectives

- Maintain organized animal records.
- Track animal health, feeding schedules, breeding, and behavior.
- Support timely medical care and routine health checks.
- Improve zoo resource management.
- Support better administrative decision-making.
- Encourage efficient and organized zoo operations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend interactions |
| Bootstrap | Responsive UI components |
| XAMPP | Local development server |
| phpMyAdmin | Database management |

## 📂 Project Structure

```text
zoo-management-system/
│
├── admin/          # Admin panel
├── animals/        # Animal management
├── assets/         # CSS, JavaScript and images
├── build/          # Build resources
├── classes/        # PHP classes
├── database/       # Database resources
├── dist/           # Distribution files
├── inc/            # Included files
├── libs/           # Libraries
├── plugins/        # Plugins
├── uploads/        # Uploaded files
│
├── config.php
├── initialize.php
├── index.php
├── home.php
├── about.php
├── contact.php
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Install XAMPP

Download and install XAMPP:

https://www.apachefriends.org/

### 2. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/khollampushkar/zoo-management-system.git
```

### 3. Move Project to XAMPP

Copy the downloaded project folder into:

```text
C:\xampp\htdocs\
```

Make sure the folder name is:

```text
zms
```

### 4. Start XAMPP Services

Open XAMPP Control Panel and start:

- Apache
- MySQL

### 5. Create and Import the Database

1. Open phpMyAdmin:

   http://localhost/phpmyadmin/

2. Create a database named:

   `db_zms`

3. Select the database.
4. Open the Import tab.
5. Choose the project's `db_zms.sql` file.
6. Click Import / Go.

### 6. Configure Database Connection

Open the database configuration files, including `initialize.php`, and configure the connection settings for your local MySQL installation.

Typical XAMPP defaults:

```php
DB_SERVER = localhost
DB_USERNAME = root
DB_PASSWORD = 
DB_NAME = db_zms
```

Adjust these values according to your local configuration.

### 7. Run the Application

Open your browser and visit:

http://localhost/zms/

---

## 🗄️ Database Information

**Database Name:** `db_zms`

**Database Type:** MySQL

**Database Management:** phpMyAdmin

Import the supplied SQL file before running the application.

## 📐 System Design

The project presentation includes the following system design diagrams:

- Entity Relationship (ER) Diagram
- Class Diagram
- Use Case Diagram
- Activity Diagram
- Sequence Diagram
- Deployment Diagram

These diagrams describe the system structure, interactions, and proposed workflows.

## 🚀 Future Enhancements

Potential improvements for the system include:

- Advanced animal health monitoring.
- Automated feeding and medical reminders.
- Visitor ticket booking and management.
- Staff scheduling and management.
- Inventory and resource tracking.
- Advanced reports and analytics.

## 👨‍💻 Author

**Pushkar Khollam**

GitHub: https://github.com/khollampushkar

---

## 📄 License

This project is intended for educational and learning purposes.

---

⭐ If you find this project interesting, consider giving the repository a star!
