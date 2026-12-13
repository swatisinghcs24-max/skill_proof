# SkillProof – Practical Skill Verification & Student Portfolio Portal

SkillProof is a web-based platform designed to help students showcase their practical skills, upload supporting evidence, and get their skills verified by an administrator.

## About the Project

SkillProof provides a centralized platform where students can maintain their skill profiles and submit certificates, project documents, and other evidence for verification.

Administrators can review submissions, approve or reject evidence, and provide feedback.

## Features

### Student Module
- Student Registration and Login
- Student Dashboard
- Add and Manage Skills
- Select Proficiency Levels
- Upload Skill Evidence (PDF, JPG, PNG)
- Track Verification Status
- View Admin Remarks

### Admin Module
- Admin Login
- Admin Dashboard
- View Registered Students
- Review Uploaded Evidence
- Approve or Reject Evidence
- Provide Verification Remarks
- Maintain Verification Logs

## Technologies Used

- Frontend: HTML, CSS, JavaScript
- Backend: PHP
- Database: MySQL
- Local Server: XAMPP
- Code Editor: Visual Studio Code

## Project Structure

```text
SkillProof/
│
├── admin/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── config/
├── database/
├── includes/
├── student/
├── uploads/
├── index.php
├── login.php
├── register.php
├── logout.php
└── create_admin.php
```

## Installation and Setup

1. Install XAMPP.
2. Clone or download this repository.
3. Place the SkillProof folder inside the XAMPP `htdocs` directory.
4. Start Apache and MySQL.
5. Open phpMyAdmin.
6. Create a database named `skillproof_db`.
7. Import `database/skillproof_db.sql`.
8. Configure database credentials in `config/db.php`.
9. Open the following URL in your browser:

```text
http://localhost/Skill
