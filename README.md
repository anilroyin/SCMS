
<h1 align="center">Smart Coaching Management System (SCMS)</h1>

<p align="center">
  A centralized web application for managing the academic, administrative, financial, scheduling, and communication activities of a coaching center.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-Framework-000000?logo=express" alt="Express.js">
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Gemini-AI-4285F4?logo=google" alt="Google Gemini">
</p>

---

<p align="center">
  <a href="https://scms.anilroy.in">
    <img src="https://img.shields.io/badge/Live_Demo-Access_SCMS-00897B?style=for-the-badge" alt="Live Demo">
  </a>
</p>

## Table of Contents

- [About the Project](#about-the-project)
- [Research Background](#research-background)
- [Project Objectives](#project-objectives)
- [Main Features](#main-features)
- [Fee and Commission Management](#fee-and-commission-management)
- [Financial Management](#financial-management)
- [Siksha AI](#siksha-ai)
- [Security and Authentication](#security-and-authentication)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Development Methodology](#development-methodology)
- [Testing and Evaluation](#testing-and-evaluation)
- [Project Scope and Limitations](#project-scope-and-limitations)
- [Future Improvements](#future-improvements)
- [Project Status](#project-status)
- [Academic Project Details](#academic-project-details)
- [Author](#author)
- [Acknowledgment](#acknowledgment)

## About the Project

The **Smart Coaching Management System (SCMS)** is a web application developed to manage the daily operations of a coaching center. The application is based on the practical management requirements of Siksham Coaching Center, Jalpaiguri, West Bengal, India.

SCMS brings student records, teacher records, subject enrollment, teacher assignments, fees, payments, class schedules, notifications, and financial information together within a single application.

The system provides separate dashboards for administrators, teachers, and students. Each user can access information and system features according to their assigned role and permissions.

The application was developed using the MERN stack and includes an integrated AI assistant named Siksha AI.

## Research Background

The daily operation of a coaching center involves several academic, administrative, and financial activities. These activities are often managed using printed forms, physical registers, Excel spreadsheets, handwritten fee receipts, and communication platforms such as WhatsApp.

Although these methods support daily operations, managing information becomes difficult as the number of students, teachers, and records increases.

The study was conducted at Siksham Coaching Center, which had approximately 120 students, 13 teachers, and one administrator at the time of the study.

The existing management processes were studied through direct observation, informal discussions with teachers, and a review of existing records.

SCMS was developed based on the problems and management requirements identified during this study.

## Project Objectives

The main objective of this project is to develop a centralized web application that simplifies coaching center management.

The specific objectives are:

- Study the existing management practices of the coaching center.
- Identify difficulties associated with manual management methods.
- Maintain student and teacher records in a centralized system.
- Manage subjects, student enrollment, and teacher assignments.
- Manage subject-wise fees, discounts, payments, and outstanding dues.
- Calculate teacher payments and center earnings based on actual fee collections and individual commission arrangements.
- Provide role-based access to administrators, teachers, and students.
- Manage expenses, teacher contributions, and financial reports.
- Integrate an AI assistant to support information retrieval and other user requirements.
- Evaluate the functionality and efficiency of the developed system.

## Main Features

### Administrator Dashboard

The administrator manages the academic, administrative, financial, and scheduling activities of the coaching center.

- Manage student records and unique student IDs.
- Manage teacher records and unique teacher IDs.
- Manage subjects and student enrollment.
- Assign teachers to students and subjects.
- Manage subject-wise fees and individual discounts.
- Record student fee payments.
- Track outstanding student dues.
- Generate digital fee receipts automatically.
- Manage individual teacher commission arrangements.
- Calculate teacher earnings and center earnings.
- Maintain teacher payment records.
- Manage class schedules.
- Record coaching center expenses.
- Manage teacher contributions.
- Send notifications to teachers and students.
- View monthly and annual financial summaries.
- Access Siksha AI.

### Teacher Dashboard

Teachers can access information related to their assigned students, subjects, schedules, and earnings.

- View personal profile and teacher ID.
- View assigned students and subjects.
- View student strength.
- View relevant student fee information.
- View earnings and payment history.
- View class schedules.
- View contribution details.
- Send notifications to students.
- Receive relevant notifications.
- Access Siksha AI.

### Student Dashboard

Students can access their academic and financial information without contacting the administrator for routine queries.

- View personal profile and student ID.
- View enrolled subjects and assigned teachers.
- View class schedules.
- View subject-wise fee details.
- View applicable fee discounts.
- View fee payment history.
- View outstanding dues.
- View and download digital fee receipts.
- Receive notifications and announcements.
- Access Siksha AI for learning and relevant information.

## Fee and Commission Management

SCMS follows a subject-wise fee structure. A student may enroll in multiple subjects under the same teacher or different teachers.

The system supports individual student discounts and different commission percentages for teachers.

Teachers are not treated as fixed-salary employees under the business model studied in this project. Their earnings depend on student fee collections and their individual commission arrangements with the coaching center.

### Fee Calculation

```text
Discount Amount = Original Subject Fee × Discount Percentage / 100

Net Subject Fee = Original Subject Fee − Discount Amount
```

### Commission Calculation

The coaching center's commission and the teacher's earnings are calculated based on the actual amount collected.

```text
Center Share = Collected Amount × Commission Percentage / 100

Teacher Share = Collected Amount − Center Share
```

### Example

Suppose a student enrolls in Mathematics with a monthly fee of ₹1,000. The student receives a 10% discount, and the coaching center retains a 20% commission.

| Description | Amount |
|---|---:|
| Original Subject Fee | ₹1,000 |
| Discount (10%) | ₹100 |
| Net Subject Fee | ₹900 |
| Amount Collected | ₹900 |
| Center Share (20%) | ₹180 |
| Teacher Share | ₹720 |

The commission percentage is configurable according to the individual arrangement between the coaching center and each teacher. It is not fixed for all teachers.

### Digital Fee Receipt Generation

When the administrator records a student fee payment, SCMS automatically generates a digital fee receipt.

Students can access their payment history and download their receipts through their dashboard.

This reduces the need to prepare handwritten fee receipts and makes payment records easier to maintain and retrieve.

## Financial Management

The financial management module helps the administrator maintain and review the financial records of the coaching center.

The module covers:

- Student fee collections.
- Outstanding student dues.
- Teacher earnings and payments.
- Coaching center earnings.
- Coaching center expenses.
- Teacher contribution records.
- Received and outstanding contributions.
- Monthly financial summaries.
- Annual financial summaries.

The system supports expenses covered directly by the coaching center as well as expenses shared among teachers.

It also maintains records of allocated, paid, and outstanding teacher contributions.

## Siksha AI

Siksha AI is an AI assistant integrated into SCMS using the Google Gemini API.

The assistant supports administrators, teachers, and students according to their assigned roles and access permissions.

### Main Capabilities

- Retrieve relevant system information.
- Answer user queries.
- Support learning activities.
- Provide relevant financial insights.
- Generate text-based reports.
- Help users access information more conveniently.

### Public AI Assistant

SCMS also provides a separate public AI assistant on the login page.

The public assistant provides general information about SCMS and its functionality. It does not have access to the internal records of the coaching center.

## Security and Authentication

SCMS includes authentication and access control mechanisms to restrict unauthorized access to system information.

### Authentication

The system uses JSON Web Tokens (JWT) for user authentication.

### Role-Based Access Control

The application provides three main user roles:

| Role | Access |
|---|---|
| Administrator | Academic, administrative, financial, and system management functions |
| Teacher | Assigned students, subjects, earnings, schedules, and relevant information |
| Student | Personal records, enrolled subjects, fees, receipts, schedules, and notifications |

Users can access information and system features according to their assigned roles and permissions.

### Password Reset

SCMS provides a password reset feature for users who forget their passwords.

The Gmail API is integrated into the application to send password reset emails.

### Data Validation

Data validation is used to check user input and maintain consistency in system records.

Sensitive configuration values, API credentials, and database connection details are maintained through environment variables.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Frontend Build Tool | Vite |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| API Architecture | REST API |
| Authentication | JSON Web Token (JWT) |
| Access Control | Role-Based Access Control (RBAC) |
| AI Integration | Google Gemini API |
| Email Integration | Gmail API |
| API Testing | Postman |
| Version Control | Git |
| Repository Hosting | GitHub |

## System Architecture

SCMS follows a client-server architecture.

The React frontend communicates with the Express backend through REST APIs. The backend handles application logic, authentication, access control, financial calculations, and database operations.

MongoDB is used to store and manage application records. External APIs support AI functionality and email communication.

```mermaid
flowchart TD
    A[Administrator] --> D[React Frontend]
    B[Teacher] --> D
    C[Student] --> D

    D <-->|HTTP Requests and Responses| E[Node.js and Express Backend]

    E <-->|Database Operations| F[(MongoDB)]
    E <-->|AI Requests and Responses| G[Google Gemini API]
    E -->|Password Reset Emails| H[Gmail API]
```

### API Communication

The application uses HTTP request methods to perform different operations.

| HTTP Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create new records |
| PUT | Replace or update existing records |
| PATCH | Partially update existing records |
| DELETE | Remove records |

API requests and responses were tested using Postman during development.

## Project Structure

```text
SCMS/
├── client/        # React frontend
├── server/        # Node.js and Express backend
├── README.md      # Project documentation
└── .gitignore     # Files excluded from version control
```

The frontend and backend are maintained separately to keep the application organized and easier to develop and maintain.

## Getting Started

Follow the instructions below to set up the application in a local development environment.

### Prerequisites

- Node.js
- npm
- Git
- MongoDB database
- Google Gemini API credentials
- Gmail API credentials

### 1. Clone the Repository

```bash
git clone https://github.com/anilroyin/SCMS.git
cd SCMS
```

### 2. Install Backend Dependencies

```bash
cd server
npm install
```

### 3. Install Frontend Dependencies

```bash
cd ../client
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory.

The backend requires configuration values for the database connection, authentication, AI integration, and email services.

The following is an example of the basic backend configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Additional environment variables are required for the Google Gemini API and Gmail API integrations.

Refer to the backend configuration for the complete list of required environment variables.

Do not commit actual API keys, database credentials, JWT secrets, or `.env` files to the repository.

### 5. Start the Backend

Open a terminal in the project directory and run:

```bash
cd server
npm run dev
```

### 6. Start the Frontend

Open a separate terminal in the project directory and run:

```bash
cd client
npm run dev
```

Open the local development URL displayed in the frontend terminal to access the application.

## Development Methodology

The study followed a descriptive and exploratory research design with an applied system development orientation.

SCMS was developed using an iterative development approach. Each major module was designed, developed, tested, and refined before integration with other modules.

The development process involved:

1. Study of existing management practices.
2. Requirement analysis.
3. System and database design.
4. Frontend and backend development.
5. API development and integration.
6. Functional testing.
7. System refinement.
8. Documentation and evaluation.

The development focused on representing the actual management processes and business rules of the coaching center.

## Testing and Evaluation

SCMS was evaluated through functional testing and processing time comparisons.

Functional testing was conducted to compare actual system results with expected results using selected test scenarios.

The evaluation covered important system functions, including record management, financial calculations, payment recording, receipt generation, and information access.

The processing times of selected administrative tasks were also compared with the existing management methods.

The evaluation showed that SCMS reduced the time required to complete selected administrative tasks and produced the expected results for the tested functions.

Detailed testing procedures, results, and findings are documented in the academic project report.

## Project Scope and Limitations

SCMS was developed to address the academic, administrative, financial, scheduling, and communication requirements of a coaching center.

The application is based on the management practices and business rules identified at Siksham Coaching Center.

The current version does not aim to replace a complete learning management system or an enterprise accounting system.

Features such as online fee payments, online examinations, live video classes, and advanced attendance management are outside the scope of the current version.

The evaluation was conducted using selected records and test scenarios. The results should be understood within the scope of the study.

## Future Improvements

The following features are recommended for future development:

- Online payment gateway integration.
- Digital attendance management for students and teachers.
- Digital study material management.
- Automated SMS and WhatsApp notifications.
- Dedicated mobile application.
- Push notifications.
- Enhanced financial reporting and data export.
- Audit trails and activity logging.
- Multiple coaching center branch management.
- Student examination and performance tracking.
- Automated data backups.
- Further improvements in data protection.

## Project Status

**Academic project development completed and submitted.**

The Smart Coaching Management System has been developed and evaluated as part of the Bachelor of Computer Applications (BCA) major project.

The academic project report and viva were submitted on December 11, 2026.

Future development may include additional features, performance improvements, and further testing.

## Academic Project Details

| Particular | Details |
|---|---|
| Project Title | Smart Coaching Management System (SCMS) |
| Project Type | BCA Major Project |
| Project Area | Information Technology |
| Degree | Bachelor of Computer Applications (BCA) |
| Semester | VI |
| University | Amity University Online |
| Academic Year | 2024–2027 |
| Study Organization | Siksham Coaching Center |
| Study Location | Jalpaiguri, West Bengal, India |
| Project Guide | Tanmoy Ghosh |
| Guide Designation | Assistant Professor |
| Guide Department | School of Computer Science |
| Guide Institution | Inspiria Knowledge Campus |
| Project Developer | Anil Roy |

## Author

**Anil Roy**

BCA Student, Amity University Online

Web Developer and Educator

- GitHub: [github.com/anilroyin](https://github.com/anilroyin)
- Website: [anilroy.in](https://anilroy.in)

## Acknowledgment

I would like to express my gratitude to my project guide, Tanmoy Ghosh, Assistant Professor, School of Computer Science, Inspiria Knowledge Campus, for his guidance and support during this project.

I would also like to thank the teachers and administration of Siksham Coaching Center for their cooperation and for helping me understand the practical management requirements of a coaching center.

I am thankful to Amity University Online for providing me with the opportunity to apply my academic knowledge and technical skills through this major project.

---

<p align="center">
  <strong>Smart Coaching Management System (SCMS)</strong>
  <br>
  Developed by Anil Roy
  <br>
  BCA Major Project | Amity University Online
</p>
