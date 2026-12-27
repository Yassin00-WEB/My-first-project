[README (1).md](https://github.com/user-attachments/files/36898443/README.1.md)
# Parking Services & Reservation Management System

A C-based desktop application for managing parking-related transport services, reservations, and service assignments, developed using GTK 2.

---

## 📌 Project Overview

**Parking Services & Reservation Management System** is a graphical desktop application designed to simplify the management of transport services and reservation-related operations.

The application provides an interface for users to manage transport services, handle reservations, and organize service assignments.

### Main Features

- User registration and login interface.
- Transport service management.
- Add, search, display, modify, and delete services (CRUD).
- Management of transport types and service categories.
- Seat and vehicle registration information.
- Reservation management.
- Quick reservation interface.
- Reservation-to-service assignment.
- Local data storage using text files.

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **C** | Application development |
| **GTK 2** | Graphical user interface |
| **Glade** | GUI interface design |
| **GLib** | Supporting libraries |
| **GCC** | Compilation |
| **GNU Make** | Build automation |
| **GNU Autotools** | Build configuration |

---

## 🏗️ Application Architecture

```mermaid
flowchart TD
    A[Desktop Application] --> B[GTK 2 Interface]
    B --> C[Authentication]
    B --> D[Service Management]
    B --> E[Reservation Management]
    B --> F[Service Assignment]

    D --> G[Service Operations]
    E --> H[Reservation Operations]

    G --> I[(Text File Storage)]
    H --> I
    F --> I
