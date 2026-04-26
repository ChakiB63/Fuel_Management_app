
🚀 Engine Fuel Consumption Management System

📌 Overview
The Engine Fuel Consumption Management System is a full-stack web application designed to monitor, manage, and analyze fuel consumption across multiple engines.
It provides a real-time, data-driven interface for tracking usage, identifying trends, and enabling better operational decisions through intuitive dashboards and analytics.

🧠 Problem Statement
Managing fuel consumption manually across multiple engines quickly becomes:
Error-prone
Hard to track over time
Difficult to analyze for optimization

This project solves these challenges by introducing:
✔ Structured data storage
✔ Real-time updates
✔ Interactive analytics
✔ Scalable architecture

✨ Key Features
⚙️ Engine Management
Add new engines with:
Unique matricule
Engine name
Centralized engine registry

⛽ Consumption Tracking
Record fuel consumption per engine
Attach optional notes for context
Historical data persistence

📊 Analytics Dashboard
Visualize fuel consumption over time
Interactive charts
Trend analysis

🔍 Advanced Filtering
Filter by:
Engine
Date range
Enables precise analysis and comparisons

⚡ Real-Time Updates
Instant UI refresh after data changes
Ensures dashboards always reflect the latest state

🖥️ Application Preview
Dashboard View
![alt text](screenshots/dashboard_1.png) ![alt text](screenshots/dashboard_2.png) ![alt text](screenshots/dashboard_3.png)
Analytics View
![alt text](screenshots/analytics_3.png) ![alt text](screenshots/analytics_2.png) ![alt text](screenshots/analytics_1.png)

🏗️ Architecture
The project follows a clean separation of concerns:
/
│
├── Front/   → React + Vite frontend
└── Back/    → Spring Boot backend

🔹 Backend (Spring Boot)
RESTful API design
Business logic & validation
Data persistence layer

🔹 Frontend (React + Vite)
Component-based architecture
Reactive state updates
Data visualization (charts)

🔹 Database (PostgreSQL)
Relational schema
Optimized for time-series consumption data

🧰 Tech Stack
Backend
Spring Boot
Spring Data JPA
PostgreSQL
Frontend
React
Vite
Axios
Charting Library (e.g., Chart.js / Recharts)

🔄 Data Flow
User submits data (engine or consumption)
Frontend sends request via REST API
Backend processes and stores data in PostgreSQL
UI refreshes automatically with updated data
Charts update dynamically

📈 Key Design Decisions
✅ Real-Time UX
Instead of requiring manual refresh:
State is updated immediately after API calls
Provides seamless user experience

✅ Modular Structure
Frontend and backend are fully decoupled
Enables independent scaling and deployment

✅ Time-Series Focus
Data model optimized for:
Filtering
Aggregation
Visualization


🚀 Getting Started

🔧 Prerequisites
Node.js (v18+)
Java 17+
PostgreSQL

▶️ Backend Setup
cd Back
./mvnw spring-boot:run
Configure your application.properties:
spring.datasource.url=jdbc:postgresql://localhost:5432/engine_db
spring.datasource.username=your_user
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

💻 Frontend Setup
cd Front
npm install
npm run dev

📊 Future Improvements
🔐 Authentication & role-based access
📉 Advanced analytics (forecasting, anomaly detection)
📤 Export reports (PDF/Excel)
🌍 Deployment (Docker + CI/CD)
🔔 Alerts on abnormal consumption

🧩 What This Project Demonstrates
This project highlights strong skills in:
Full-stack development
REST API design
Data visualization
Real-time UI updates
Clean architecture practices
Working with relational databases

📬 Contact
Feel free to reach out for collaboration or opportunities.