# 🏨 Hotel Management System

A Java desktop application for managing day-to-day hotel operations: rooms, customers, employees, check-in and check-out. It uses **Java Swing** for the interface and **MySQL** for the database. I built it as an academic project to practise making a full desktop application backed by a database.

🌐 **Project page:** https://arifkhan18.github.io/Hotel_Management_System/

---

## ✨ Features

### 🔐 Authentication
- Login screen that checks staff credentials against the `login` table.

### 🛎️ Reception
- **New Customer Check-In:** register guests with ID details and assign an available room. The room is marked *Occupied* automatically.
- **Room Search:** filter rooms by bed type and availability.
- **Update Check-In Status:** edit a guest's room, status and deposit, and see the pending amount based on the room price.
- **Update Room Status:** change availability and cleaning status.
- **Check-Out:** remove the guest record and set the room back to *Available*.
- **View Records:** customer list, room list, employee list, manager list and departments.

### 🛠️ Admin
- **Add Employee:** store name, age, gender, job, salary, phone, email and NID.
- **Add Rooms:** set room number, availability, cleaning status, price and bed type.

### 🎨 UI
- Splash screen with a live clock, a dashboard with menu navigation, and custom-styled buttons.

---

## 🛠️ Tech Stack

| Layer      | Technology                    |
|------------|-------------------------------|
| Language   | Java (JDK 8+)                 |
| GUI        | Java Swing / AWT              |
| Database   | MySQL                         |
| Connector  | MySQL Connector/J (JDBC)      |
| IDE/Build  | NetBeans (Apache Ant)         |

---

## 📂 Project Structure

```text
Hotel_Management_System/
├── src/
│   ├── hotel/management/system/
│   │   ├── HotelManagementSystem.java  # Entry point / splash screen
│   │   ├── Login.java                  # Staff login
│   │   ├── Dashboard.java              # Main menu (Reception / Admin)
│   │   ├── Reception.java              # Reception hub
│   │   ├── NewCustomer.java            # Guest check-in
│   │   ├── CheckOut.java               # Guest check-out
│   │   ├── UpdateCheck.java            # Update check-in details
│   │   ├── UpdateRoom.java             # Update room status
│   │   ├── SearchRoom.java             # Search rooms
│   │   ├── Room.java                   # All rooms
│   │   ├── CustomerInfo.java           # All customers
│   │   ├── Employee.java               # All employees
│   │   ├── ManagerInfo.java            # Managers
│   │   ├── Department.java             # Departments
│   │   ├── AddEmployee.java            # Add employee
│   │   ├── AddRoom.java                # Add room
│   │   ├── ButtonStyle.java            # Custom button styling
│   │   └── Conn.java                   # MySQL connection
│   └── icons/                          # Images and icons
├── nbproject/                          # NetBeans config
├── build.xml                           # Ant build script
└── manifest.mf
```

---

## 🗄️ Database

Database name: **`hmsv`**

Tables used: `login`, `customer`, `room`, `employee`, `department`.

The connection settings are in `Conn.java`:

```java
DriverManager.getConnection("jdbc:mysql:///hmsv", "root", "");
```

Change the username and password to match your MySQL setup.

---

## 🚀 Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/ArifKhan18/Hotel_Management_System.git
   ```
2. **Set up MySQL:** create the `hmsv` database and the tables listed above, then add a user to `login`.
3. **Add MySQL Connector/J** to the project libraries.
4. **Open in NetBeans** (or any Java IDE) and run `HotelManagementSystem.java`.

---

## 🔮 Future Improvements
- Use `PreparedStatement` to prevent SQL injection.
- Hash stored passwords.
- Generate invoices and reports as PDFs.
- Add an SQL schema/seed script.

---

## 👤 Author

**Md Arif Khan** · [GitHub](https://github.com/ArifKhan18)
