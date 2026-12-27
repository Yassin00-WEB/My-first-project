# Parking & Reservation Management System

**A desktop application developed in C and GTK 2 for managing transport services, parking-related information, and reservations.**

This repository also includes an academic project on **Linear Programming and Sensitivity Analysis**, implemented in Python using SciPy.

---

## 📌 Project Overview

The repository brings together two technical projects:

### 1. Parking & Reservation Management Application

A graphical desktop application designed to organize transport services and reservation operations.

**Key Features**

- User interface for application access.
- Transport service management.
- Add, search, modify, and delete service records.
- Reservation management.
- Reservation search and modification.
- Service and reservation assignment.
- Management of parking and seat information.
- Local data persistence using text files.

### 2. Linear Programming & Sensitivity Analysis

A Python-based study focused on solving optimization problems and evaluating the impact of resource and price variations on optimal decisions.

**Key Topics**

- Mathematical formulation of linear programming problems.
- Objective functions and resource constraints.
- Numerical optimization using `scipy.optimize.linprog`.
- Optimal production planning.
- Identification of active constraints.
- Marginal costs and shadow prices.
- Sensitivity analysis of selling prices.
- Sensitivity analysis of raw material availability.
- Graphical analysis of optimization results.

---

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | C |
| Graphical Interface | GTK 2 |
| Interface Design | Glade |
| Build System | GNU Autotools |
| Compiler | GCC |
| Scientific Computing | Python, NumPy |
| Optimization | SciPy |
| Data Visualization | Matplotlib |
| Interactive Environment | Jupyter Notebook |

---

## 🏗️ Application Architecture

The desktop application follows a modular C structure, separating the graphical interface, event callbacks, and business operations.

```mermaid
flowchart TD
    A[Desktop Application] --> B[GTK 2 Interface]
    B --> C[User Interface]
    B --> D[Event Callbacks]
    D --> E[Service Management]
    D --> F[Reservation Management]
    E --> G[File Storage]
    F --> G
    G --> H[Text Files]
```

### Optimization Workflow

```mermaid
flowchart TD
    A[Optimization Problem] --> B[Mathematical Modeling]
    B --> C[Objective Function]
    B --> D[Resource Constraints]
    C --> E[Python and SciPy]
    D --> E
    E --> F[Optimal Solution]
    F --> G[Sensitivity Analysis]
    G --> H[Results and Visualizations]
```

---

## 📂 Project Structure

```text
My-first-project/
│
├── src/
│   ├── main.c
│   ├── interface.c
│   ├── interface.h
│   ├── callbacks.c
│   ├── callbacks.h
│   ├── support.c
│   ├── support.h
│   ├── service.c
│   ├── service.h
│   ├── Reservation.c
│   ├── Reservation.h
│   ├── services.txt
│   ├── utilisateurs.txt
│   ├── Affectation.txt
│   └── Accées_Rapide.txt
│
├── k/
│   └── Legacy project files
│
├── TP_Programmation_lin...
│   └── Linear Programming Notebook
│
├── configure
├── configure.in
├── Makefile.am
├── autogen.sh
└── README.md
```

---

## 📊 Linear Programming Case Study

The notebook includes a production optimization problem involving two products and three resource constraints.

The objective is to maximize revenue:

\[
\max Z = 1200x_1 + 1000x_2
\]

Subject to:

\[
10x_1 + 5x_2 \leq 200
\]

\[
2x_1 + 3x_2 \leq 60
\]

\[
x_1 \leq 34
\]

\[
x_1,x_2 \geq 0
\]

The study uses Python and SciPy to calculate the optimal solution and investigate how changes in selling prices and available resources influence production decisions.

The notebook also includes graphical interpretations of sensitivity analysis.

---

## 💾 Data Management

The C application uses text files for local data storage.

| File | Purpose |
|---|---|
| `services.txt` | Transport service records |
| `utilisateurs.txt` | User information |
| `Affectation.txt` | Assignment information |
| `Accées_Rapide.txt` | Quick reservation information |

---

## 🎯 Skills Demonstrated

- C programming and modular software development.
- Graphical user interface development with GTK.
- Event-driven programming.
- File handling and data management.
- Application logic and CRUD operations.
- Mathematical modeling and optimization.
- Numerical analysis with Python and SciPy.
- Sensitivity analysis and data visualization.

---

## 🔮 Future Improvements

- Modernize the graphical interface using GTK 3 or GTK 4.
- Replace text-file storage with a relational database.
- Improve authentication and data validation.
- Refactor the application into clearer software modules.
- Add automated testing.
- Extend optimization scenarios and analytical visualizations.

---

## 🎓 Academic Project

This work combines desktop software development and operational research, providing practical experience in C programming, graphical interface design, data management, mathematical optimization, and scientific computing.

**Developed as part of an engineering academic project.**
