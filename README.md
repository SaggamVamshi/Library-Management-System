# Library Management System

A web-based Library Management System developed using **Python Flask and MySQL** to simplify and automate library operations.

## Project Overview

The Library Management System helps administrators manage books, students, book transactions, due dates, and late fine calculations through a simple and user-friendly dashboard.

## Features

- Admin Login and Authentication
- Dashboard with Library Statistics
- Add, Update and Delete Books
- Student Registration and Management
- Search and View Books
- Issue and Return Books
- Due Date Tracking
- Automatic Late Fine Calculation
- Transaction and Reports Management
- MySQL Database Integration

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend Programming |
| Flask | Web Framework |
| MySQL | Database |
| HTML5 | Web Structure |
| CSS3 | Styling |
| JavaScript | Frontend Interactivity |
| Bootstrap (if used) | Responsive UI |

## Project Structure

```text
Library_Management_System/
│
├── app.py
├── config.py
├── database.py
├── requirements.txt
├── README.md
│
├── database/
│   └── library.sql
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
│
└── templates/
    ├── 500.html
    ├── base.html
    ├── books.html
    ├── dashboard.html
    ├── issue.html
    ├── login.html
    ├── reports.html
    └── students.html
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SaggamVamshi/Library-Management-System.git
```

### 2. Navigate to the Project Folder

```bash
cd Library-Management-System
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure MySQL Database

- Start your MySQL server.
- Create the library database.
- Import `database/library.sql` using MySQL Workbench.
- Configure database credentials using environment variables.

### 7. Run the Application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## Database

MySQL is used to store and manage:

- Book Details
- Student Information
- Issue and Return Transactions
- Due Dates and Fine Records

## Future Enhancements

- Email Notifications for Due Dates
- Book Reservation System
- Advanced Search and Filtering
- Role-Based Access Control

## Author

**Saggam Vamshi**

GitHub: https://github.com/SaggamVamshi

## License

This project is developed for educational and academic purposes.

