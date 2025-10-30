## 1. Introduction
The purpose of this document is to describe the overall architecture, system components, and design rationale of the Personal Finance & Budgeting App. This app is a full-stack web-based system developed using Django for the backend, React for the frontend, and SQLite as the database. The system is designed to help users record their income and expenses, set budgets, and view financial summaries efficiently and securely.

The design ensures modularity, scalability, data consistency, and ease of maintenance through the use of layered architecture and RESTful APIs.

## 2. System Overview
The application follows a three-tier architecture consisting of:

Presentation Layer (Frontend) – User interface built with React.

Application Layer (Backend) – Django framework handles business logic and API endpoints.

Data Layer (Database) – SQLite stores persistent data such as user details, transactions, and budgets.

The interaction between layers follows REST principles, ensuring clear separation of concerns and modularity.

## 3. Architectural Design
### 3.1 Architectural Pattern
The system adopts the Model–View–Controller (MVC) pattern as provided by Django. This pattern separates the system into three interconnected components:

Model: Defines the data structure and interacts with the database using Django ORM.

View: Handles logic and controls data flow between model and user interface.

Controller (Template + React Frontend): Manages how data is presented to the user through API calls.

## 3.2 Architecture Diagram (Description)
<img width="854" height="562" alt="image" src="https://github.com/user-attachments/assets/ddd6ad91-3af9-42f2-a285-b14e96cb02aa" />
The frontend communicates with the backend via REST APIs (GET, POST, PUT, DELETE). Django interacts with SQLite through its ORM for CRUD operations.

## 4. Component Design
4.1 Frontend Components (React)

Login & Registration Component: Handles secure user login and signup.

Dashboard Component: Displays total balance, budgets, and recent transactions.

Transaction Component: Allows users to add, edit, or delete transactions.

Budget Component: Enables users to set spending limits and view alerts.

Report Component: Provides summary reports with charts and analytics.

Each component interacts with backend APIs using Axios for HTTP requests and dynamically updates the UI using React’s state management.

## 4.2 Backend Components (Django)

The User Authentication Module manages secure registration, login, and logout using Django’s built-in authentication system. Passwords are hashed, and tokens are used for session management to ensure data security.

The Account Management Module enables users to create and manage multiple financial accounts such as bank, wallet, or credit card accounts. It maintains account balances and ensures synchronization with related transactions.

The Category Management Module organizes transactions under specific income or expense categories, allowing easy tracking and reporting of financial activities.

The Transaction Management Module handles all CRUD operations for income and expense records. It validates data, updates account balances, and interacts closely with the Account and Category modules.

## 4.3 Database Design

The application uses SQLite, a lightweight relational database suitable for web applications.

Main Tables:

User

Fields: user_id, username, email, password

Purpose: Stores authentication details.

Account

Fields: account_id, user_id, account_name, type, balance

Purpose: Stores multiple user accounts.

Category

Fields: category_id, user_id, name, type

Purpose: Defines spending or income categories.

Transaction

Fields: transaction_id, account_id, category_id, amount, date, description, type

Purpose: Records financial transactions.

Budget

Fields: budget_id, user_id, category_id, limit_amount, spent_amount, month

Purpose: Manages budget limits and progress tracking.

Relationships:

One user can have multiple accounts and budgets.

Each transaction belongs to one account and one category.

Foreign keys maintain relational integrity across tables.

## 5. Data Flow Design
### 5.1 Process Flow

User logs into the app → React sends credentials to Django via POST API.

Django validates and returns authentication token.

User performs actions (add transaction, create budget).

React sends API requests (POST/GET/PUT/DELETE).

Django processes data through its models and ORM → updates SQLite.

Django returns response JSON → React updates the UI accordingly.

### 5.2 Example Flow: Add New Expense

User enters expense details in frontend form.

Data sent via POST request to /api/transactions/.

Django validates data and saves record in Transaction table.

Response { “message”: “Transaction added successfully” } returned.

React updates transaction history dynamically.

## 10. Conclusion

The design and architecture of the Personal Finance & Budgeting App provide a robust and modular foundation for efficient financial tracking. The use of Django REST Framework, React, and SQLite ensures secure data management, clear separation of concerns, and scalability for future expansion. This design supports user needs while maintaining performance, reliability, and maintainability.