# Online-Shopping-Store
Jakarta EE 10 admin panel for online shopping with JSP, Servlet, MySQL

# 🛍️ Online Shopping Store - Admin Panel

A modern, feature-rich admin dashboard for managing an online shopping store, built with **Jakarta EE 10**, **JSP**, **Servlets**, **JSTL**, and **MySQL**.

[![Java Version](https://img.shields.io/badge/Java-21-blue.svg)](https://openjdk.org/projects/jdk/21/)
[![Jakarta EE](https://img.shields.io/badge/Jakarta%20EE-10-red.svg)](https://jakarta.ee/)
[![Tomcat](https://img.shields.io/badge/Tomcat-11-orange.svg)](https://tomcat.apache.org/)
[![MySQL](https://img.shields.io/badge/MySQL-9.1-blue.svg)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Table of Contents

- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation Guide](#-installation-guide)
- [Database Setup](#-database-setup)
- [Configuration](#-configuration)
- [Running the Application](#-running-the-application)
- [License](#-license)

---

## ✨ Features

### Core Functionality
* **🔐 Admin Authentication** – Secure login system with session management.
* **👥 User Management** – Create, read, update, and delete customer accounts.
* **📦 Product Management** – Manage product inventory, pricing, and descriptions.
* **📊 Order Item Tracking** – Monitor and manage customer orders.
* **🚚 Delivery Address Management** – Handle customer shipping addresses.

### User Interface
* **🎨 Modern UI** – Dark-themed responsive dashboard.
* **🔄 Modal Forms** – Seamless CRUD operations without page reload.
* **📱 Responsive Design** – Works on desktop, tablet, and mobile devices.
* **⚡ Real-time Actions** – Instant updates with JavaScript modals.

### Security Features
* **🔒 Session Management** – 30-minute session timeout.
* **🚪 Automatic Logout** – Secure session invalidation.
* **🛡️ Authentication Filter** – Protected admin routes.
* **🔑 Password Protection** – Secure admin authentication.

---

## 🛠️ Technology Stack

| Category | Technology | Version |
| :--- | :--- | :--- |
| **Jakarta EE** | Servlet API | 6.0 |
| | JSP API | 3.1 |
| | JSTL | 3.0 |
| **Server** | Apache Tomcat | 11 |
| **Database** | MySQL | 9.1 |
| **JDBC Driver** | MySQL Connector/J | 9.1.0 |
| **Language** | Java | 21 |
| **Build Tool** | Maven | 3.9+ |
| **IDE** | Eclipse IDE for Enterprise Java | 2023-12+ |

---

## 📁 Project Structure

```text
Online-Shopping-Store/
├── src/main/java/com/shop/
│   ├── model/                  # Entity classes
│   ├── service/                # Business logic layer
│   ├── servlet/                # Controller layer
│   └── util/                   # DBConnection & ConnectionData
├── src/main/webapp/
│   ├── admin/                  # Admin interface
│   │   ├── partials/           # Header, Middle, Footer components
│   │   ├── css/                # styles.css
│   │   ├── script/             # script.js
│   │   ├── assets/             # Images and icons
│   │   ├── loginPage.jsp
│   │   ├── manageUser.jsp
│   │   ├── manageProduct.jsp
│   │   ├── manageOrderItem.jsp
│   │   └── manageDeliveryAddress.jsp
│   └── WEB-INF/                # web.xml (Deployment descriptor)
└── pom.xml                     # Maven configuration


📋 Prerequisites
Before you begin, ensure you have the following installed:

Java JDK 21 or higher

Apache Tomcat 11 (Jakarta EE compatible)

MySQL 9.1 or higher

Eclipse IDE for Enterprise Java (recommended) or IntelliJ IDEA

Maven 3.9+



🚀 Installation Guide
1. Clone the Repository
Bash
git clone [https://github.com/yourusername/online-shopping-store-admin.git](https://github.com/yourusername/online-shopping-store-admin.git)
cd online-shopping-store-admin
2. Import to Eclipse IDE
Open Eclipse IDE.

Go to File → Import → Existing Maven Projects.

Browse to the project directory and select it.

Click Finish.

3. Configure Tomcat 11 in Eclipse
Window → Preferences → Server → Runtime Environments.

Click Add → Select Apache Tomcat v11.0.

Browse to your Tomcat 11 installation directory.

Click Finish.

4. Update Project Facets
Right-click project → Properties → Project Facets.

Set Dynamic Web Module to 6.0 and Java to 21.

Under Runtimes, check Apache Tomcat v11.0.

Click Apply and Close.

🗄️ Database Setup

1. Create Database
SQL
CREATE DATABASE onlineshopping;
USE onlineshopping;
2. Create Tables
SQL
-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(100) NOT NULL,
    phone_number VARCHAR(20),
    user_type ENUM('User', 'Admin') DEFAULT 'User'
);

-- Products table
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT DEFAULT 0
);

-- Order items table
CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Delivery addresses table
CREATE TABLE delivery_addresses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    address_line_1 VARCHAR(255) NOT NULL,
    address_line_2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    phone_number VARCHAR(20) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
3. Insert Sample Data
SQL
-- Create admin user
INSERT INTO users (first_name, last_name, email, password, phone_number, user_type) 
VALUES ('Admin', 'User', 'admin@example.com', 'admin123', '1234567890', 'Admin');


⚙️ Configuration
Database Connection
Update src/main/java/com/shop/util/ConnectionData.java:

Java
package com.shop.util;

public class ConnectionData {
    public static final String DATABASE = "onlineshopping";
    public static final String USERNAME = "your_mysql_username";
    public static final String PASSWORD = "your_mysql_password";
}


🚀 Running the Application
Right-click on Tomcat server in Eclipse.

Select Add and Remove and add the project.

Right-click on Tomcat and select Start.

Open your browser and navigate to:
http://localhost:8080/Online-Shopping-Store/admin/loginPage.jsp
