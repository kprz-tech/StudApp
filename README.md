# StudApp: Student Task Management System

StudApp is a web-based **Student Task Management System** developed using PHP and MySQL. It serves as a collaborative platform where Admins, Project Managers (Teachers/Group Leaders), and Students can seamlessly track, manage, and report on project lifecycles and task progressions.

---

## 🛠️ Tech Stack & Environment

* **Backend:** PHP
* **Database:** MySQL
* **Frontend & Design:** HTML5, JavaScript, jQuery, Ajax, Bootstrap 5 (Responsive Design)
* **Local Server Software:** XAMPP
* **Optimized Browsers:** Google Chrome, Opera, Mozilla Firefox

---

## 👥 User Roles & Permissions

* **Admin:** Holds core authority within the system. Responsible for User Management (CRUD), including creating and maintaining user profiles and access permissions.
* **Project Manager (Teachers / Group Leaders):** Oversees project and task execution. They create and manage projects, assign specific tasks to students/groupmates, and monitor project status.
* **Student:** Responsible for executing assigned tasks, updating task progress, and submitting productivity reports.

---

## 🚀 System Features

1.  **Secure Login Page:** Restricts access to authorized personnel to safeguard sensitive project and student data.
2.  **Home Page Dashboard:** A centralized hub providing a quick, high-level overview of ongoing projects, pending tasks, and recent system updates.
3.  **Project Management (CRUD):** Allows Project Managers to effortlessly Create, Read, Update, and Delete projects.
4.  **Task List Page:** Organizes and breaks down projects into distinct tasks, facilitating easy prioritization and allocation based on project requirements.
5.  **Progress Form:** Empowers students to update their individual task completion status, fostering transparency and accountability.
6.  **Report Generation:** Generates insightful summary reports to track overall project performance and identify bottlenecks.
7.  **User Management (CRUD):** Efficient tools for administrators to manage user credentials, roles, and authorization levels.
8.  **Real-Time Project Status:** Offers real-time visibility into project metrics to enable proactive planning and mitigate risks or delays.
9.  **Responsive Design:** Fully optimized with Bootstrap to ensure seamless accessibility across different devices and modern web browsers.

---

### 🖥️ Application Screenshots

#### Admin Dashboard
![Admin Dashboard](studapp_admin.png)

#### User Management
![User Management](studapp_user.png)

#### View Task Page
![View Task Page](studapp_viewtask.png)

## 📂 Project Structure

```text
studapp/
├── assets/            # CSS, JavaScript (jQuery/Ajax libs), and Bootstrap files
├── config/            # Database connection configuration (db_connect.php)
├── database/          # MySQL database schema script (.sql file)
├── includes/          # Reusable UI elements (header, footer, sidebar)
├── views/             # Core pages (login, dashboard, project, task forms)
├── index.php          # Main landing / authentication gateway
└── README.md          # Project documentation
