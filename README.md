# CI3 Student CRUD

A minimal Student Information System showing create, read, update and delete operations in CodeIgniter 3 with MySQL.

![PHP](https://img.shields.io/badge/PHP-5.4%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.0.6-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Overview

A small starter project from May 2016. It sets up CodeIgniter 3.0.6 with a working CRUD module and a SQL dump, as a clean reference for the framework's MVC pattern, Query Builder and form handling.

## Features

- List all students on a dashboard.
- Add a student (name, address, class, phone, marks).
- Edit and delete students.

## Routes

| Path | Action |
|------|--------|
| `index.php/Student` | Dashboard: list all students |
| `index.php/Student/addStudent` | Add form (GET) / create (POST) |
| `index.php/Student/editStudent/{id}` | Edit form (GET) / update (POST) |
| `index.php/Student/deleteStudent/{id}` | Delete a student |

## Project Structure

```
application/
  controllers/Student.php
  models/Student_model.php
  views/student/        student_dashboard.php, add_new.php, edit.php
sql/studentapp.sql      table `student_info` + sample rows
```

## Getting Started

1. Clone into `htdocs/CI3` (base URL `http://localhost/CI3/`).
2. Import the database:
   ```bash
   mysql -u root -p -e "CREATE DATABASE studentapp"
   mysql -u root -p studentapp < sql/studentapp.sql
   ```
3. Adjust the credentials in `application/config/database.php` if needed.
4. Open `http://localhost/CI3/index.php/Student`.

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
