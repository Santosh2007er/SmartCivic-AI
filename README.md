# SmartCivic AI
### AI-Powered Smart Civic Issue Detection
*Supporting Sustainable Cities and Communities (SDG 11)*

---

## 📌 Project Overview

**SmartCivic AI** is a full-stack civic issue reporting and tracking platform designed to help identify and manage urban infrastructure problems.

Citizens can upload images of civic issues such as potholes, garbage accumulation, damaged roads, and broken streetlights. The application uses a computer vision classification system to identify issues, estimate confidence scores, suggest severity levels, capture GPS coordinates, and track complaints through a four-stage resolution workflow.

---

## 🚀 Key Modules & Capabilities

| Module | Feature Description |
|---|---|
| **Module 1: Home Page** | Responsive interface, statistics, workflow overview, civic issue map preview, and SDG 11 alignment. |
| **Module 2: Citizen Login & Registration** | JWT authentication, bcrypt password hashing, and demo login options. |
| **Module 3: Report a Civic Issue** | Image uploads, drag-and-drop functionality, AI recognition, GPS capture, and interactive map location selection. |
| **Module 4: AI Issue Detection** | Identifies potholes, garbage accumulation, damaged roads, and broken streetlights with confidence scores and severity suggestions. |
| **Module 5: Location Tracking** | Leaflet and OpenStreetMap integration, location markers, and geographical visualization of reported issues. |
| **Module 6: Complaint Tracking** | Complaint ID search, four-stage progress tracking, and officer notes. |
| **Module 7: Admin Dashboard** | KPI statistics, Chart.js visualizations, complaint management, and status updates. |

---

## 🛠️ Technology Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Node.js, Express.js, REST APIs, CORS, Multer
- **Database:** MySQL with `mysql2/promise`
- **AI / Computer Vision:** Pre-trained computer vision classifier with feature extraction heuristics and confidence metrics
- **Mapping & GIS:** Leaflet.js, OpenStreetMap
- **Visual Analytics:** Chart.js

---

## 📂 Project Directory Structure

```text
smart-civic-issue-detection/
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── report.html
│   ├── track.html
│   ├── dashboard.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── main.js
│       ├── auth.js
│       ├── report.js
│       ├── track.js
│       └── dashboard.js
├── backend/
│   ├── server.js
│   ├── config/
│   │   └── db.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── complaintRoutes.js
│   │   └── aiRoutes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── complaintController.js
│   │   └── aiController.js
│   ├── models/
│   │   ├── userModel.js
│   │   └── complaintModel.js
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── uploadMiddleware.js
│   └── uploads/
│       └── samples/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── .env.example
├── package.json
└── README.md
```

---

## 💻 Installation & Execution Guide (Windows)

### 1. Install Node.js

1. Visit [https://nodejs.org](https://nodejs.org).
2. Download the LTS version for Windows.
3. Run the installer.
4. Verify the installation:

```powershell
node -v
npm -v
```

### 2. Install Dependencies

Open PowerShell or Command Prompt inside the project directory:

```powershell
npm install
```

### 3. Configure MySQL

You can use MySQL Community Server, XAMPP, or WampServer.

- Ensure the MySQL server is running.
- Default port: `3306`
- Configure your database username and password.

### 4. Create the Database

Create the database using MySQL:

```sql
CREATE DATABASE smart_civic_db;
```

Import the provided schema and seed files using MySQL Workbench or your preferred MySQL client.

### 5. Configure Environment Variables

Create a `.env` file in the project root and configure the required environment variables.

Example:

```ini
PORT=5000
NODE_ENV=development

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=smart_civic_db
DB_PORT=3306

JWT_SECRET=replace_with_a_secure_secret
JWT_EXPIRES_IN=7d
```

### 6. Start the Server

Run the following command:

```powershell
npm start
```

### 7. Access the Application

Open your browser and visit:

- **Home Page:** http://localhost:5000
- **Report an Issue:** http://localhost:5000/report.html
- **Track Complaint:** http://localhost:5000/track.html
- **Admin Dashboard:** http://localhost:5000/dashboard.html
- **Login:** http://localhost:5000/login.html

---

## 🎯 Features & Evaluation Checklist

- [x] Responsive smart-city user interface
- [x] Citizen authentication and registration
- [x] AI-powered civic issue classification
- [x] Confidence score and severity estimation
- [x] Manual prediction correction
- [x] GPS location capture
- [x] Interactive Leaflet map
- [x] Complaint tracking system
- [x] Four-stage resolution workflow
- [x] Admin dashboard with statistics
- [x] Chart.js visual analytics
- [x] Complaint status management
- [x] MySQL database integration

---

## 🌍 Sustainable Development Goal

**SDG 11 – Sustainable Cities and Communities**

SmartCivic AI aims to support sustainable urban environments by making civic issue reporting, geographical visualization, prioritization, and complaint tracking more accessible through technology.

---

## 📄 License

This project is currently under development.
