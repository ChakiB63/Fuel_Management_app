
# Engine Fuel Consumption Management System

A full-stack web application to monitor, manage, and analyze fuel consumption across multiple engines. The app provides real-time dashboards, historical data, and filtering to help teams make data-driven decisions.

## Problem Statement

Managing fuel consumption manually across many engines is error-prone, hard to track over time, and difficult to analyze. This project addresses those problems by providing:

- Structured data storage
- Real-time updates
- Interactive analytics
- Scalable architecture

## Key Features

- Engine management (add/edit engines with unique identifiers)
- Consumption tracking with optional notes and historical persistence
- Analytics dashboard with interactive charts and trend analysis
- Advanced filtering (by engine and date range)
- Real-time UI updates after data changes

## Application Preview

Dashboard View

![Dashboard 1](screenshots/dashboard_1.png)
![Dashboard 2](screenshots/dashboard_2.png)
![Dashboard 3](screenshots/dashboard_3.png)

Analytics View

![Analytics 1](screenshots/analytics_1.png)
![Analytics 2](screenshots/analytics_2.png)
![Analytics 3](screenshots/analytics_3.png)

## Architecture

```
/
│
├── Front/   → React + Vite frontend
└── Back/    → Spring Boot backend
```

### Backend (Spring Boot)

- RESTful API
- Business logic & validation
- Data persistence (JPA)

### Frontend (React + Vite)

- Component-based UI
- Reactive state and data fetching
- Charting for visualization

### Database (PostgreSQL)

- Relational schema optimized for time-series consumption data

## Tech Stack

- Backend: Spring Boot, Spring Data JPA
- Database: PostgreSQL
- Frontend: React, Vite, Axios
- Charts: Chart.js / Recharts (or similar)

## Data Flow

1. User submits engine or consumption data in the UI
2. Frontend calls the backend REST API
3. Backend validates and stores data in PostgreSQL
4. Frontend updates state and charts refresh

## Getting Started

### Prerequisites

- Node.js (v18+)
- Java 17+
- PostgreSQL

### Backend (development)

Open a terminal and run:

```bash
cd Back
./mvnw spring-boot:run
```

On Windows you can run `mvnw.cmd` if `./mvnw` is not supported.

Configure `src/main/resources/application.properties` (or `target/classes/application.properties`) with your database settings, for example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/engine_db
spring.datasource.username=your_user
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

### Frontend (development)

```bash
cd Front
npm install
npm run dev
```

## Future Improvements

- Authentication & role-based access
- Advanced analytics (forecasting, anomaly detection)
- Export reports (PDF/Excel)
- Dockerized deployment and CI/CD
- Alerts on abnormal consumption

## What This Project Demonstrates

- Full-stack development
- REST API design
- Data visualization and time-series handling
- Real-time UI updates
- Clean, modular architecture

## Contact

Feel free to reach out for collaboration or questions.