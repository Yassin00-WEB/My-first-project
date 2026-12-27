Parking Services & Reservation Management System

A C-based desktop application for managing parking-related transport services, reservations, and service assignments, developed with GTK 2. The repository also includes a Python notebook exploring linear programming and sensitivity analysis for operational decision-making.

📌 Project Overview

This repository brings together two academic projects:

1. Parking Services & Reservation Management

A graphical desktop application designed to manage transport services and reservation-related operations.

Main functionalities identified in the source code:

User registration and login interface.

Transport service management.

Add, search, display, modify, and delete services.

Management of transport types and service categories.

Seat and vehicle registration information.

Reservation operations and quick reservation interface.

Reservation-to-service assignment.

File-based data storage using text files.

2. Linear Programming & Sensitivity Analysis

A Python Jupyter Notebook dedicated to solving optimization problems and studying how changes in available resources and economic parameters affect optimal decisions.

Topics covered:

Linear programming formulation.

Objective functions and constraints.

Optimization using the Simplex-based HiGHS solver.

Optimal production and resource allocation.

Sensitivity analysis on product selling prices.

Sensitivity analysis on raw material availability.

Shadow prices and resource constraints.

Graphical representation of optimization results.

🛠️ Technologies Used

Technology

Purpose

C

Application development

GTK 2

Graphical user interface

Glade

GUI interface design

GNU Autotools

Build configuration

GCC

C compilation

Python

Optimization and numerical analysis

Jupyter Notebook

Interactive analysis

NumPy

Numerical computations

SciPy

Linear programming solver

Matplotlib

Data visualization

🏗️ Application Architecture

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

    J[Python Jupyter Notebook] --> K[Linear Programming]
    K --> L[Optimization with SciPy]
    L --> M[Sensitivity Analysis]
    M --> N[Matplotlib Visualizations]

📂 Project Structure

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
│   └── Legacy application files
│
├── TP_Programmation_linéaire_sensibilité.ipynb
├── configure
├── configure.in
├── Makefile.am
├── autogen.sh
└── README.md

⚙️ Installation & Setup

Part 1 – Desktop Application (C / GTK 2)

Prerequisites

The application requires a compatible Linux environment with:

GCC

GTK 2 development libraries

GLib development libraries

GNU Make

Autoconf and Automake

pkg-config

On Debian/Ubuntu, install the required packages:

sudo apt update

sudo apt install build-essential \
    libgtk2.0-dev \
    libglib2.0-dev \
    pkg-config \
    autoconf \
    automake \
    libtool \
    gettext

Build the application

Clone the repository:

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

Navigate to the project directory:

cd YOUR_REPOSITORY

Generate the build configuration if necessary:

./autogen.sh

Configure and compile:

./configure
make

Note: The repository contains legacy Autotools configuration files. Depending on the Linux distribution and installed tool versions, the build configuration may require adjustments before compilation.

Part 2 – Python Optimization Notebook

Prerequisites

Python 3

Jupyter Notebook

NumPy

SciPy

Matplotlib

Install the dependencies:

pip install numpy scipy matplotlib jupyter

Launch Jupyter Notebook:

jupyter notebook

Open:

TP_Programmation_linéaire_sensibilité.ipynb

Run the notebook cells to explore the optimization models and sensitivity analysis.

📊 Linear Programming Methodology

The notebook uses the scipy.optimize.linprog() function to solve constrained optimization problems.

A general maximization problem can be expressed as:

[
\max Z = c_1x_1+c_2x_2
]

Subject to:

[
Ax \leq b
]

[
x_1,x_2 \geq 0
]

Since linprog() minimizes by default, the objective coefficients are negated to solve maximization problems.

The notebook explores the effects of changing:

Product selling prices.

Raw material availability.

Water resource availability.

Available labor hours.

Production constraints.

Results are analyzed using optimal decision variables, objective values, constraint slacks, and graphical representations.

🔍 Data Storage

The desktop application uses local text files for storing application information, including:

services.txt – Transport service information.

utilisateurs.txt – User-related information.

Affectation.txt – Assignment records.

Accées_Rapide.txt – Quick reservation records.

The current implementation uses file-based storage rather than a relational database.

🚧 Current Limitations

The desktop application relies on the legacy GTK 2 toolkit.

Data persistence is based on text files.

The repository does not currently provide a documented automated test suite.

The build configuration may require maintenance on modern Linux systems.

The notebook uses predefined optimization scenarios and assumptions.

🔮 Future Improvements

Modernize the graphical interface.

Migrate from GTK 2 to GTK 3 or GTK 4.

Introduce a relational database such as MySQL or PostgreSQL.

Improve authentication and credential protection.

Add input validation and error handling.

Separate application logic from interface callbacks.

Add automated tests.

Extend optimization models with additional constraints and scenarios.

Improve visualization and reporting of sensitivity analysis.

🎓 Academic Context

This repository contains practical work combining desktop application development in C, graphical interface programming, reservation management, and mathematical optimization.

It demonstrates the application of software engineering concepts alongside operational research techniques.

Developed as an academic project.
