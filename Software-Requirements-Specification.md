## Table of Contents
1. Introduction

	1.1 Purpose of the Document

	1.2 Product Scope (The Personal Finance & Budgeting App)

2. General Description

	2.1 Product Perspective and System Context

	2.2 User Classes and Characteristics

	2.3 Operating Environment

	2.4 General Constraints

3. Functional Requirements

 	3.1 User Authentication Module (Login, Register, Logout)

	3.2 Transaction Management Module (CRUD Operations)

	3.3 Budgeting & Tracking Module

	3.4 Reporting & Visualization Module

4. Interface Requirements

	4.1 User Interfaces (UI)

	4.3 Software Interfaces (APIs, Databases)

5. Performance Requirements

	5.1 Response Time

	5.2 Resource Utilization

6. Design Constraints

	6.1 Technical Stack 

	6.2 Database Choice
 
 	6.3 Development Standard

7. Non-Functional Attributes

	7.1 Security

	7.2 Reliability

	7.3 Usability

8. Appendices

	8.1 Data Model/Entity Relationship Diagram (ERD)


---

## **1. Introduction**
### **1.1 Purpose of the Document**
To clearly define the functional and non-functional requirements for the Personal Finance & Budgeting App.

This SRS serves as the foundational agreement between the stakeholders (Project Manager, Leads) and the development team regarding the final deliverable.

It will guide the development process, facilitate testing, and serve as a reference for maintenance.

### **1.2 Product Scope (The Personal Finance & Budgeting App)**
A concise re-statement of the product's goal: To provide individuals with a secure, web-based tool for systematic personal income and expense tracking, budget creation, and financial reporting.

In-Scope: User registration/login, transaction entry (income/expense), category management, budget setting (monthly/yearly), dashboard visualization, alert system, data storage (SQLite).

Out-of-Scope (for initial release): Direct bank integration, investment tracking, tax preparation features, mobile native applications.

## **2. General Description**
### **2.1 Product Perspective and System Context:**
The application is a standalone web-based system with a dedicated backend (Django/SQLite) and a rich client-side interface (React).It is not an integrated part of a larger system.
System Components: React Frontend $\leftrightarrow$ Django REST API $\leftrightarrow$ SQLite Database.

### **2.2 User Classes and Characteristics**

End User (Primary): Any individual using the app to manage their own finances.	Must be authenticated; Needs intuitive UI; Requires data privacy and security.

Administrator (Secondary): Team member responsible for deployment, monitoring, and maintenance.	Requires backend access; Needs monitoring logs and system health reports.

### **2.3 Operating Environment**
Frontend: Modern web browsers (Chrome, Firefox, Edge, Safari) on desktop and mobile devices.

Backend/Server: Linux-based OS (e.g., Ubuntu/Docker), Python 3.x environment, Django Web Framework.

Database: SQLite (local/lightweight for initial deployment).

### **2.4 General Constraints**
Technology Constraint: Must be developed using the specified stack (Django, SQLite, React).

Security/Compliance: Data must be encrypted in transit (SSL/TLS) and at rest. User passwords must be hashed.

Development Constraint: Must adhere to defined project milestones and schedule.

### **3. Functional Requirements**

3.1.1. Auth: The System shall allow a user to register with a unique email and password.

3.1.2. Auth: The System shall require a password to be hashed using bcrypt before storage.

3.2.1. Transactions: The System shall allow the user to record a new transaction (Income or Expense) with mandatory fields: Amount, Date, Category, and Description.

3.2.2. Transactions: The System shall allow the user to modify or delete any previously recorded transaction.

3.3.1. Budgeting: The System shall allow the user to create a budget for any selected category (e.g., Groceries) for a defined period (e.g., Monthly: $500).

3.3.2. Budgeting: The System shall, in real-time, track current spending against the set budget for all active categories.

3.4.1. Reporting: The System shall display a dashboard with a visual breakdown (e.g., Pie Chart) of spending by category for the current month budget.

## **4. Interface Requirements**
### 4.1 User Interfaces (UI) Design: 

UI shall follow modern, responsive design principles (React).

Accessibility: UI shall be easily navigable on both desktop and mobile screen sizes.

Data Entry: Transaction forms shall validate input fields (e.g., amount must be a number $\ge 0$).

### **4.2 Software Interfaces**

Backend API: A RESTful API shall be provided by Django to handle all data exchange between the React frontend and the SQLite database.

API Security: All API endpoints shall require authenticated tokens (e.g., JWT).

Database: The application shall interface with a single SQLite database instance.

## **5. Performance Requirements**

### 5.1 Response Time: 
The dashboard and transaction lists shall load within 3 seconds for an average dataset of up to 5,000 transactions.

### 5.2 Scalability: 
The database structure (SQLite) shall support a single user storing up to 10,000 records without noticeable degradation in performance.

## 6. Design Constraints

### 6.1 Technical Stack: 
The primary programming language is Python (Django) for the backend and JavaScript (React) for the frontend. Deviation requires formal approval.

### 6.2 Database Choice: 
The initial database must be SQLite 3 to ensure easy deployment and maintainability for a lightweight application.

### 6.3 Development Standard: 
All code must adhere to respective coding standards (e.g., PEP 8 for Python).

## **7. Non-Functional Attributes**

### 7.1 Security
Encryption: All data transmission between the client and server shall use SSL/TLS encryption.Access Control: Users shall only be able to view, modify, or delete their own financial data.

### 7.2 Reliability
Data Integrity: The system shall ensure that all data saved to the database is atomic and consistent (ACID properties).Uptime: The system shall aim for an uptime of 99.5%.

### 7.3 Usability
Ease of Use: A new user shall be able to record their first transaction within 60 seconds of logging in.Error Handling: The system shall display clear, human-readable error messages for all failed operations.

## 8. Appendices
### 8.1 Data Model/Entity Relationship Diagram (ERD)
<img width="1313" height="1189" alt="erd" src="https://github.com/user-attachments/assets/7c817e65-3405-4f9e-9311-290ed99eb8d8" />
