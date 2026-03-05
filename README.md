# hotel-management-system-python
Menu-driven Hotel Management System built using Python and MySQL

# Taj Hotel Management System

## Overview

The Taj Hotel Management System is a command-line based application developed using Python and MySQL.  
The system allows administrators to manage hotel rooms and guests to check room availability, book rooms, and cancel bookings.

This project simulates the basic operations of a hotel reservation system and demonstrates how Python can interact with a MySQL database.

---

## Features

Admin Portal
- Add new rooms
- Update room prices
- Delete rooms
- View all bookings

Guest Portal
- Check room availability
- Book a room
- Cancel a booking

---

## Tools & Technologies Used

Python

MySQL

MySQL Connector (mysql.connector)

Jupyter Notebook / Python environment

---

## What I Learned

While building this project I learned:

- How to connect Python with MySQL databases
- How to create and manage tables using SQL
- Executing SQL queries using Python
- Handling user input and menu-driven programs
- Implementing a basic database-driven application

This project helped me understand how backend logic and databases work together in real-world systems.

---

## Code Structure

The program follows a menu-driven structure:

1. Database Connection
Python connects to the MySQL database using mysql.connector.

2. Table Creation
Two tables are created:
- rooms
- bookings

3. Main Menu
The system provides two main portals:
- Admin Portal
- Guest Portal

4. Admin Functions
Admin can:
- Add rooms
- Update room price
- Delete rooms
- View booking records

5. Guest Functions
Guests can:
- Check available rooms
- Book a room
- Cancel an existing booking

6. Database Updates
Room status automatically changes between "Available" and "Occupied" depending on bookings.

---

## Future Improvements

Possible improvements include:

- Adding a graphical user interface (GUI)
- Password authentication for admin
- Better input validation
- Automated room allocation
