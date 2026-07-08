# ClientSync

A modern Customer Relationship Management (CRM) application built for freelancers and small businesses to efficiently manage clients, projects, and invoices through a centralized dashboard. ClientSync provides an intuitive interface for organizing business operations while demonstrating modern React development practices.

---

## Overview

ClientSync streamlines client management by consolidating customer information, project tracking, invoice management, and business insights into a single application.

The project is designed as a lightweight CRM solution that enables users to maintain organized records, monitor ongoing projects, manage invoices, and visualize key business metrics through an interactive dashboard.

---

## Key Features

### Dashboard

- Business overview with key performance metrics
- Total clients, projects, and invoices
- Revenue summary
- Paid and pending invoice statistics
- Recent activity overview

### Client Management

- Create new client records
- Update existing client information
- Delete clients
- Search and browse clients
- Maintain contact information

### Project Management

- Create and manage projects
- Associate projects with clients
- Track project status
- Monitor project budgets
- Update project information

### Invoice Management

- Generate invoices
- Link invoices to clients and projects
- Update payment status
- Track pending and completed payments
- View invoice history

### User Experience

- Responsive interface
- Fast client-side navigation
- Toast notifications
- Clean and modern UI
- Optimized development workflow using Vite

---

## Technology Stack

### Frontend

- React.js
- Vite
- Tailwind CSS
- React Router DOM

### Backend

- JSON Server

### API & Utilities

- Axios
- React Toastify

---

## Project Structure

```
ClientSync/
│
├── src/
│   ├── api/
│   ├── components/
│   ├── pages/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── db.json
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/suryateja116/ClientSync-Freelancer-CRM.git
```

Navigate to the project directory

```bash
cd ClientSync-Freelancer-CRM
```

Install project dependencies

```bash
npm install
```

Start the mock backend

```bash
npm run server
```

The backend will run at:

```text
http://localhost:5000
```

Start the development server

```bash
npm run dev
```

Open your browser and visit:

```text
http://localhost:5173
```

To create a production build

```bash
npm run build
```
---

## API Endpoints

### Clients

```
GET      /clients
POST     /clients
PUT      /clients/:id
DELETE   /clients/:id
```

### Projects

```
GET      /projects
POST     /projects
PUT      /projects/:id
DELETE   /projects/:id
```

### Invoices

```
GET      /invoices
POST     /invoices
PUT      /invoices/:id
DELETE   /invoices/:id
```

---

## Screenshots

Add screenshots of the application inside a `screenshots` folder and reference them here.

- Dashboard
- Clients
- Projects
- Invoices
- Add Client
- Add Project
- Add Invoice

---

## Future Enhancements

- User authentication and authorization
- Cloud database integration
- PDF invoice generation
- Interactive analytics and reporting
- Email notifications
- Multi-user collaboration
- Dark mode
- Role-based access control

---
