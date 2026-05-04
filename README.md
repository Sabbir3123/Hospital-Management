# Hospital Management System

A PHP and MySQL based Hospital Management System built as a web application.

## Overview

This project provides a hospital management website with separate login portals for administrators and doctors. It uses PHP for server-side logic, MySQL for the database, and HTML/CSS/JavaScript for frontend pages.

## Features

- Admin login and dashboard
- Doctor login portal
- Patient management and medical records
- Equipment and pharmacy management
- Payroll and employee management
- Laboratory test and report handling
- Responsive frontend layout with Bootstrap styling

## Technology Stack

- PHP
- MySQL / MariaDB
- HTML5
- CSS3
- JavaScript
- Bootstrap 4
- Font Awesome icons

## Installation

1. Install XAMPP or another PHP/MySQL development environment.
2. Copy the project folder to your web server directory, for example:
   - `C:\xampp\htdocs\Hospital_Management.php`
3. Start Apache and MySQL in XAMPP.
4. Import the database file located at `DATABASE FILE/hmisphp.sql` into phpMyAdmin or using MySQL command line.
5. Open your browser and navigate to:
   - `http://localhost/Hospital_Management.php/index.php`

## Database

- Database Name: `hmisphp`
- SQL file: `DATABASE FILE/hmisphp.sql`

## Default Login Credentials

### Administrator
- Email: `admin@mail.com`
- Password: `Password@123`

### Doctor
- ID: `YDS7L`
- Password: `password`

## Project Structure

- `index.php` - main landing page
- `assets/` - CSS, JS, image, font assets
- `backend/` - backend application files
  - `admin/` - administrator portal
  - `doc/` - doctor portal
- `DATABASE FILE/` - SQL database export and project info

## Notes

- Ensure the database connection settings in the backend PHP files match your local MySQL username, password, and host.
- If using XAMPP default settings, MySQL username is usually `root` with no password.

## Developer

- Developed by Md Sabbir Hossain
- Email: `Sabbirhossain3123@gmail.com`
- LinkedIn: `https://www.linkedin.com/in/sabbir3123`
