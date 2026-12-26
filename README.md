# 🍽️ MessMate – Smart Hostel Mess Management Platform

<p align="center">
  **A centralized digital platform for smarter, more efficient hostel mess operations.**
</p>

<p align="center">
  <a href="https://mess-mate-dfsc3k7ob-hasii-s-projects.vercel.app/">Live Application</a> •
  <a href="https://github.com/Hasinipasupureddi/MessMate">GitHub Repository</a>
</p>

---

## 📌 Overview

**MessMate** is a smart hostel mess management platform designed to simplify and streamline everyday mess operations by connecting students, mess staff, and wardens through a centralized digital system.

Traditional hostel mess management often involves manual meal counting, unorganized feedback, food wastage, communication gaps, and limited operational visibility.

MessMate addresses these challenges through role-based dashboards, meal planning and voting, student feedback, complaint management, leftover food coordination, inventory tracking, and operational analytics.

The platform aims to improve coordination, support informed decision-making, and encourage more efficient food and resource management in hostel environments.

## 🌐 Live Application

**Explore the deployed application:**

[Open MessMate](https://mess-mate-dfsc3k7ob-hasii-s-projects.vercel.app/)

The application is deployed using Vercel and connected to a MySQL-compatible database hosted on TiDB Cloud.

## ✨ Key Features

### 🎓 Student Dashboard

- View daily meal information and upcoming menus.
- Opt in for upcoming meals.
- Participate in meal voting and menu preferences.
- Submit meal ratings and feedback.
- Raise complaints and track issues.
- View and claim available leftover food.
- Access personal dashboard information and notifications.

### 👨‍🍳 Mess Staff Dashboard

- Manage meal-related operational activities.
- View student meal opt-in information.
- Manage cooking tasks and preparation plans.
- Calculate ingredient requirements.
- Monitor inventory and ingredient availability.
- Manage leftover food declarations.
- Handle complaints and operational requests.
- Track food waste and procurement activities.
- View reports and operational indicators.

### 🏢 Warden Dashboard

- Monitor hostel mess operations.
- Review meal voting and feedback.
- View menu history and manage menu approvals.
- Monitor attendance-related trends and meal participation.
- Track costs, food waste, and sustainability indicators.
- Review complaints and operational insights.
- Manage user approvals.
- Access analytics and operational reports.

### 📺 Live Display

- Displays relevant live mess information.
- Helps communicate meal and operational updates.
- Uses real-time communication functionality where configured.

## 🖼️ Application Screenshots

### Authentication

![MessMate Authentication](docs/screenshots/auth-screen-updated.png)

### Student Dashboard

![Student Dashboard](docs/screenshots/student-dashboard.png)

### Mess Staff Dashboard

![Mess Staff Dashboard](docs/screenshots/staff-dashboard.png)

### Warden Dashboard

![Warden Dashboard](docs/screenshots/warden-dashboard.png)

---

## 🏗️ System Architecture

MessMate is organized into a Next.js application, supporting server-side functionality, database access modules, and real-time communication components.

```mermaid
flowchart TD
    A[Students] --> D[MessMate Platform]
    B[Mess Staff] --> D
    C[Wardens] --> D

    D --> E[Next.js Frontend]
    E --> F[API Routes]
    F --> G[Application Logic]
    G --> H[MySQL Database]

    E <--> I[Socket Communication]
    I <--> J[Socket Server]

    G --> K[Reports and Analytics]
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Frontend | Role-based dashboards and user interfaces |
| API Layer | Application endpoints and request handling |
| Application Logic | Authentication, meal operations, complaints, inventory, and related workflows |
| Database Layer | MySQL-compatible data storage and access |
| Socket Layer | Real-time communication and event handling |
| Testing Layer | Unit and integration test coverage |

For additional technical details, refer to [ARCHITECTURE.md](ARCHITECTURE.md).

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS |
| UI and Visualization | Recharts, Lucide React, Heroicons |
| Backend | Next.js API Routes, Node.js, Express |
| Database | MySQL-compatible database, TiDB Cloud |
| Database Connectivity | mysql2 |
| Authentication | JWT, bcryptjs |
| Real-time Communication | Socket.IO |
| Testing | Jest, Testing Library |
| Deployment | Vercel |
| Containerization | Docker, Docker Compose |

## 🗂️ Project Structure

The following is a simplified overview of the actual repository organization.

```text
MessMate/
│
├── docs/
│   ├── screenshots/
│   ├── api-flow.md
│   ├── architecture.md
│   ├── database-schema.md
│   ├── demo-script.md
│   └── production-readiness-checklist.md
│
├── public/
│   ├── assets/
│   │   └── images/
│   └── favicon.ico
│
├── scripts/
│   └── Database, integration and verification scripts
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── lib/
│   ├── middleware/
│   ├── routes/
│   ├── schema/
│   ├── seed/
│   ├── socket/
│   ├── Dockerfile
│   ├── index.js
│   └── package.json
│
├── src/
│   ├── app/
│   │   ├── api/
│   │   ├── live-display/
│   │   ├── mess-staff-dashboard/
│   │   ├── student-dashboard/
│   │   ├── warden-analytics/
│   │   └── page.tsx
│   │
│   ├── components/
│   │   └── ui/
│   ├── contexts/
│   ├── hooks/
│   ├── lib/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── db/
│   │   ├── menu/
│   │   ├── socket/
│   │   ├── utils/
│   │   └── validators/
│   ├── styles/
│   ├── tests/
│   │   ├── integration/
│   │   └── unit/
│   └── middleware.ts
│
├── types/
│   └── uuid.d.ts
│
├── .env.example
├── .env.production.example
├── ARCHITECTURE.md
├── DEPLOYMENT.md
├── Dockerfile
├── docker-compose.yml
├── package.json
├── README.md
└── Configuration and project documentation files
```

## 🗄️ Database

MessMate uses a MySQL-compatible database hosted on **TiDB Cloud**.

The database supports application data related to:

- User accounts and authentication.
- Student and staff information.
- Meal voting and meal preferences.
- Meal ratings and feedback.
- Complaints and notifications.
- Cooking tasks and ingredient planning.
- Inventory and procurement.
- Leftover food declarations and claims.
- Food waste tracking and operational reporting.

Database initialization and schema-related resources are maintained within the repository.

For further details, see [Database Schema Documentation](docs/database-schema.md).

## 🧪 Testing and Quality

The project includes unit and integration tests to validate important application functionality.

Testing areas include:

- Authentication and authorization flows.
- API endpoint behavior.
- Complaint management.
- Meal voting and ratings.
- Ingredient and inventory operations.
- Leftover food workflows.
- Menu approval functionality.
- Socket communication.
- Security-related failure cases.

Jest and Testing Library are used for the test setup.

Refer to `package.json` for the available test scripts and commands.

## 🚀 Local Development Setup

### Prerequisites

Make sure the following are installed:

- Node.js
- npm
- MySQL-compatible database
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Hasinipasupureddi/MessMate.git
```

### 2. Navigate to the Project

```bash
cd MessMate
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a local environment file using the provided example:

```bash
cp .env.example .env.local
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Configure the required environment variables using the placeholders and instructions in the example files and deployment documentation.

**Never commit real credentials, database passwords, JWT secrets, or other sensitive configuration values.**

### 5. Start the Development Server

```bash
npm run dev
```

Open the local application at:

```text
http://localhost:3000
```

For additional setup requirements, refer to [DEPLOYMENT.md](DEPLOYMENT.md).

## ☁️ Deployment

The application is deployed using:

- **Frontend and application hosting:** Vercel
- **Database hosting:** TiDB Cloud
- **Database connectivity:** MySQL-compatible connection

Production deployment requires the appropriate environment variables, database connectivity, and secure configuration.

Refer to [DEPLOYMENT.md](DEPLOYMENT.md) for deployment instructions and configuration details.

## 🔐 Security Considerations

Security is an important part of the application.

The project includes:

- Password hashing using bcryptjs.
- JWT-based authentication mechanisms.
- Authentication and authorization middleware.
- Environment-based configuration.
- Request validation and rate-limiting components.
- Production-oriented environment configuration.

**Security note:** Keep production credentials and secrets private. Do not add `.env` files, passwords, API keys, or private connection strings to the public repository.

## 📚 Additional Documentation

| Document | Description |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Overall application architecture |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Deployment and environment configuration |
| [docs/architecture.md](docs/architecture.md) | Detailed architecture notes |
| [docs/api-flow.md](docs/api-flow.md) | API flow documentation |
| [docs/database-schema.md](docs/database-schema.md) | Database structure |
| [docs/demo-script.md](docs/demo-script.md) | Application demonstration guide |
| [docs/production-readiness-checklist.md](docs/production-readiness-checklist.md) | Production readiness checklist |

## 🌱 Project Journey

MessMate began as an academic project developed as part of the **RTRP semester subject**.

What started as an academic project gradually evolved into a more comprehensive hostel mess management platform through additional development and feature enhancements.

The project was subsequently deployed on Vercel, marking my first application deployment experience.

It was later selected among the **Top 5 projects for showcase** at the Sridevi Women's Engineering College Silver Jubilee celebration, commemorating the institution's 25-year milestone.

The project was presented during the showcase, providing an opportunity to demonstrate its functionality and practical application.

## 👩‍💻 Contribution and Leadership

I worked on MessMate as the **Team Leader**, taking responsibility for coordinating the project development and driving its implementation.

My involvement included:

- Leading project development and feature implementation.
- Coordinating work across different application modules.
- Working on role-based application workflows.
- Contributing to deployment and database configuration.
- Improving application functionality through testing and debugging.
- Preparing the project for its academic showcase.

This project provided practical experience in application development, problem-solving, deployment, and collaborative project execution.

## 🔮 Future Enhancements

Potential areas for further improvement include:

- Enhanced analytics and predictive insights.
- More advanced food demand forecasting.
- Improved notification and communication workflows.
- Additional reporting and export capabilities.
- Further performance and scalability improvements.
- Expanded automated testing and monitoring.

## 🤝 Contributions

Suggestions, feedback, and improvements are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request describing your improvements.

## 📄 License

Refer to the repository for licensing information.

---

<p align="center">
  **MessMate – Making Hostel Mess Management Smarter.**
</p>

<p align="center">
  Built with dedication to improve everyday hostel dining operations.
</p>
