# Employee Management System (EMS)

![Stack](https://img.shields.io/badge/Stack-MERN-0f766e?style=flat)
![Frontend](https://img.shields.io/badge/Frontend-React_18_%7C_Tailwind_CSS-2563eb?style=flat&logo=react&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Node.js_%7C_Express-7c3aed?style=flat&logo=node.js&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-JWT_%7C_RBAC-16a34a?style=flat)
![License](https://img.shields.io/badge/License-MIT-0284c7?style=flat)

Full-stack Employee Management System built with the MERN stack (MongoDB, Express, React, Node.js) and Tailwind CSS, featuring role-based access control (RBAC) for Admin operations and Employee self-service workflows.

---

## Core Modules & Capabilities

| Module | Target Role | Key Capabilities | Status | Reference Path |
| :--- | :--- | :--- | :--- | :--- |
| **Authentication & RBAC** | `Admin`, `Employee` | JWT session management, protected React routing guards, `bcryptjs` password hashing | ![Active](https://img.shields.io/badge/Status-Active-16a34a?style=flat) | [`server/middleware/`](./server/middleware/) |
| **Admin Dashboard & Directory** | `Admin` | Workforce KPIs, department CRUD with search/pagination, employee onboarding, `Multer` photo uploads | ![Active](https://img.shields.io/badge/Status-Active-16a34a?style=flat) | [`frontend/src/components/`](./frontend/src/components/) |
| **Payroll & Leave Engine** | `Admin`, `Employee` | Department-based salary/allowance/deduction calculation, leave application & approval workflows | ![Active](https://img.shields.io/badge/Status-Active-16a34a?style=flat) | [`server/controllers/`](./server/controllers/) |
| **Employee Self-Service** | `Employee` | Personal profile cards, casual/annual/sick leave tracking, historical pay receipts, password updates | ![Active](https://img.shields.io/badge/Status-Active-16a34a?style=flat) | [`frontend/src/pages/`](./frontend/src/pages/) |

---

## System Architecture

The application decouples the Vite-bundled React client from the RESTful Express API and MongoDB persistence layer:

```text
[ React 18 + Tailwind Client (Port 5173) ]
                   |
                   | HTTP / Axios (JWT Bearer Token)
                   |
[ Express.js & Node.js REST API (Port 5000) ]
                   |
         +---------+---------+
         |                   |
[ MongoDB (Mongoose) ]  [ Local Disk Storage ]
  (Users, Depts,          (public/uploads/
   Payroll, Leaves)        Profile Images)
