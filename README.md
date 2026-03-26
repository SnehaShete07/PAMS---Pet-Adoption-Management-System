# 🐾 PAMS — Pet Adoption Management System

A clean, database-driven web application for managing pet adoptions, built with **Flask**, **SQLite**, and **Bootstrap 5**. PAMS provides a polished public-facing adoption experience and a practical admin dashboard for managing pets, reviewing requests, and exporting records.

---

## Overview

PAMS was designed as a compact full-stack project that demonstrates core software engineering and DBMS concepts in a real-world workflow:

- relational database design
- CRUD operations
- server-side validation
- authentication and protected routes
- search and filtering
- exportable operational data
- clean UI for both users and administrators

The application supports two primary roles:

- **Visitors / adopters** can browse pets, filter listings, and submit adoption requests.
- **Administrators** can log in, manage pets, review adoption requests, and export data to CSV.

---

## Key Features

### Public Features
- Browse available pets with a clean card-based interface
- Search by pet name, breed, or description
- Filter pets by species and gender
- View homepage statistics for total, available, adopted, and pending pets
- Submit adoption requests through a structured form
- Server-side validation for required fields and email format
- Duplicate request prevention for the same adopter and pet

### Admin Features
- Secure admin login with session-based authentication
- Dashboard with summary metrics
- Add, edit, and delete pets
- Review adoption requests by status
- Approve or reject requests
- Export pets and adoption requests as CSV files

### Technical Highlights
- Flask-based backend with Jinja templating
- SQLite database with foreign key enforcement
- Normalized schema with separate tables for pets, users, and requests
- Parameterized SQL queries for safer database access
- Custom flash messages and validation feedback
- Responsive layout using Bootstrap 5

---

## Screenshots

### 1. Home Page
Landing page with hero section, summary statistics, and recently added pets.

![Home Page](images/0.png)

### 2. Browse Pets
Search and filter pets by species and gender.

![Browse Pets](images/1.png)

### 3. Adoption Form
User-facing adoption request form for a selected pet.

![Adoption Form](images/2.png)

### 4. Validation Feedback
Form validation messages displayed when required fields are missing or invalid.

![Validation Feedback](images/3.png)

### 5. Admin Login
Simple admin authentication page.

![Admin Login](images/4.png)

### 6. Admin Dashboard
Administrative overview with KPIs and quick actions.

![Admin Dashboard](images/5.png)

### 7. Adoption Requests Management
Admin page for reviewing and managing adoption requests.

![Adoption Requests](images/6.png)

### 8. Manage Pets
Admin interface for viewing, editing, and deleting pets.

![Manage Pets](images/7.png)

### 9. Add New Pet
Form for adding new pets into the system.

![Add Pet](images/8.png)

---

## Project Structure

```text
PAMS/
├── app.py
├── database.py
├── requirements.txt
├── petadoption.db
├── images/
│   ├── 0.png
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   ├── 5.png
│   ├── 6.png
│   ├── 7.png
│   └── 8.png
├── static/
│   └── style.css
└── templates/
    ├── base.html
    ├── home.html
    ├── pets.html
    ├── adopt.html
    ├── admin_login.html
    ├── admin_dashboard.html
    ├── admin_pets.html
    ├── add_pet.html
    ├── edit_pet.html
    ├── admin_requests.html
    ├── 404.html
    └── 500.html
```

---

## System Workflow

### Public User Flow
1. User visits the homepage.
2. User browses or filters available pets.
3. User selects a pet and opens the adoption form.
4. User submits adoption details.
5. The request is stored for administrative review.

### Admin Flow
1. Admin logs in through the secure login page.
2. Admin accesses the dashboard and reviews platform statistics.
3. Admin can manage pets through create, update, and delete operations.
4. Admin reviews adoption requests and updates their status.
5. Admin exports records when needed.

---

## Database Design

The project follows a relational structure with separate entities for pets, adopters, and adoption requests.

### Main Tables
- **users**
  - stores adopter information such as name, email, phone, and address
- **pets**
  - stores pet details such as name, species, breed, age, gender, status, and image
- **adoption_requests**
  - stores the relationship between users and pets along with request status and notes

### Design Notes
- foreign keys preserve relationships between tables
- unique constraints help prevent duplicate submissions
- normalized design reduces redundancy and improves maintainability

---

## Quick Start

### Prerequisites
- Python 3.9 or later
- pip

### Installation

```bash
git clone https://github.com/yourusername/pams.git
cd pams

python -m venv venv
source venv/bin/activate
```

For Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000
```

---

## Default Admin Credentials

Use the default credentials below for local testing only:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin123` |

> Change the default credentials before deploying the project anywhere public.

---

## Validation and Safety Measures

The project includes several basic safeguards suitable for an academic or mini-project setting:

- required field validation
- email format checking
- duplicate request prevention
- session-based route protection for admin pages
- hashed admin password storage
- parameterized database queries

---

## Export Functionality

The admin panel supports CSV export for:

- pet records
- adoption request records

This makes the project useful for simple reporting, archival, and review workflows.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Bootstrap 5 |
| Templating | Jinja2 |
| Database | SQLite |
| Icons / UI | Bootstrap Icons |
| Export | CSV via Python standard library |

---

## Why This Project Matters

PAMS is a strong academic and portfolio project because it combines:

- database design
- backend logic
- frontend usability
- form handling
- role-based access control
- practical admin workflows

It demonstrates how a structured DBMS mini-project can be turned into a usable web application rather than remaining a purely theoretical exercise.

---

## Possible Future Improvements

- file upload support for pet images
- pagination for large pet catalogs
- email notifications for request approval or rejection
- stronger password hashing with `bcrypt`
- role expansion beyond a single admin
- analytics charts for adoption trends
- deployment using Docker or a cloud platform

---

## License

This project is intended for educational and portfolio use. Add a formal license such as **MIT** if you plan to publish or distribute it publicly.

---

## Author

Developed as a full-stack DBMS mini-project focused on practical pet adoption management with Flask and SQLite.
