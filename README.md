# boutique-management-system
boutique-management-system
# Boutique Management System - SRS & System Architecture

**Project Type:** Full Stack Web Application  
**Project Objective:** To develop a complete Boutique Management System to manage products, catalogue, administrators, employees, customers, inventory, orders, and business activities through a centralized web application.

## 1. Functional Requirements

### 1.1 Authentication & Login Management
- Secure Login and Logout (Email & Password authentication)
- Forgot Password and Reset Password
- Password encryption / hashing (BCrypt)
- Session management & Login attempt tracking
- Account activation and deactivation

### 1.2 Admin Management
- Create, edit, delete, or deactivate Admin accounts
- View all Admin details and assign/change Admin roles & permissions
- Maintain Super Admin access and restrict unauthorized Admin activities

### 1.3 Role-Based Access Control (RBAC)
- **Super Admin:** Complete application access & permission management
- **Admin:** Manage products, orders, and staff according to permissions
- **Manager:** Manage inventory and sales according to permissions
- **Staff:** Access assigned operations only
- **Customer:** Browse products and place orders

### 1.4 Product Catalogue & Category Management
- Create, edit, and delete products & categories/subcategories
- Upload multiple product images
- Maintain product name, description, price, size, colour, and availability
- Search, filter, and sort products by price and category

### 1.5 Inventory Management
- Add/update stock quantity and track available stock
- Generate low-stock notifications
- Maintain stock-in/stock-out records & stock history
- Automatic product availability status updates

### 1.6 Customer & Order Management
- Customer registration, profile management, and order history
- Order creation, status updates, and cancellations
- **Supported Order Statuses:** `Pending`, `Confirmed`, `Processing`, `Shipped`, `Delivered`, `Cancelled`

### 1.7 Sales, Billing & Reports Management
- Generate customer bills, apply discounts, and create PDF invoices
- Daily, monthly, product-wise, category-wise, inventory, and activity reports
- Export reports to **PDF** or **Excel**

### 1.8 Activity / Audit Log Management
- Tracks logins, logouts, product edits, price/stock updates, role changes, and order updates
- Captures User/Admin ID, username, action, module, previous value, updated value, timestamp, and IP address
- Immutable logs (normal Admins cannot edit or delete audit logs)

---

## 2. Technology Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | React.js |
| **UI Design** | HTML5, CSS3, Bootstrap |
| **Programming Language** | Java |
| **Backend Framework** | Spring Boot |
| **Database** | MySQL |
| **API Architecture** | REST API |
| **Security & Auth** | Spring Security + JWT |
| **Version Control** | Git & GitHub |
| **IDE & Testing** | VS Code, IntelliJ IDEA, Postman |

---

## 3. Database Tables (17 Normalized Tables)
`Users` • `Roles` • `Permissions` • `User_Roles` • `Role_Permissions` • `Products` • `Product_Images` • `Categories` • `Inventory` • `Stock_History` • `Customers` • `Orders` • `Order_Items` • `Payments` • `Invoices` • `Activity_Logs` • `Admin_Settings`

---

## 4. ER Diagram

```mermaid
flowchart TD
    ACTIVITY_LOG["<b>ACTIVITY_LOG</b><br/>admin & system audit logs"]
    USER["<b>USER</b><br/>admin / employee / user accounts"]
    CUSTOMER["<b>CUSTOMER</b><br/>registered clients"]
    PRODUCT["<b>PRODUCT</b><br/>boutique product inventory"]
    ORDER["<b>ORDER</b><br/>customer purchase orders"]
    CATEGORY["<b>CATEGORY</b><br/>product categories & subcategories"]
    INVENTORY["<b>INVENTORY</b><br/>stock tracking"]
    PAYMENT["<b>PAYMENT</b><br/>billing & transactions"]
    INVOICE["<b>INVOICE</b><br/>generated customer invoices"]

    PERFORMS{"performs"}
    HAS_ACC{"has account"}
    MANAGES{"manages"}
    PLACES{"places"}
    CONTAINS{"contains"}
    BELONGS{"belongs to"}
    HAS_INV{"has"}
    PAID_VIA{"paid via"}
    GENERATES{"generates"}

    ACTIVITY_LOG ---|"M"| PERFORMS ---|"1"| USER
    USER ---|"1"| HAS_ACC ---|"1"| CUSTOMER
    USER ---|"1"| MANAGES ---|"M"| PRODUCT
    CUSTOMER ---|"1"| PLACES ---|"M"| ORDER
    PRODUCT ---|"M"| CONTAINS ---|"M"| ORDER
    PRODUCT ---|"M"| BELONGS ---|"1"| CATEGORY
    PRODUCT ---|"1"| HAS_INV ---|"1"| INVENTORY
    ORDER ---|"1"| PAID_VIA ---|"1"| PAYMENT
    ORDER ---|"1"| GENERATES ---|"1"| INVOICE

## 5. System Architecture

flowchart LR
    Users["<b>Users</b><br/>Super Admin, Admin, Manager, Staff, Customer"]

    subgraph BuildDeploy["Build & Deploy"]
        direction TB
        Dev["Developer & Admin (VS Code / IntelliJ)"]
        Git["GitHub Repository"]
        Build["Maven & NPM Build"]
        Dev --> Git --> Build
    end

    subgraph Backend["Backend Server (Spring Boot)"]
        direction TB
        Sec["Security Gateway (Spring Security + JWT + RBAC)"]
        Ctrl["REST API Controllers (/auth, /admin, /products, /orders, /billing)"]
        Svc["Service Layer (Order/Billing Logic, Low-Stock Alerts, Audit Logs)"]
        DB[("MySQL Database (17 Tables)")]
        Sec --> Ctrl --> Svc --> DB
    end

    subgraph Frontend["Client Browser (React.js)"]
        direction TB
        UI["UI Layer (Dashboards, Storefront, POS Billing)"]
        Logic["Logic (JWT Route Protection, Search/Filter, Cart)"]
        DataL["Axios HTTP Client & localStorage"]
        UI --> Logic --> DataL
    end

    subgraph External["External & Browser Services"]
        direction TB
        Pay["Payment Gateway (Stripe / Razorpay)"]
        Email["SMTP Email Service (Alerts & Reset Password)"]
        Docs["PDF Invoice & Excel Report Export"]
    end

    Users -->|"opens app"| UI
    Build -->|"deploy"| Backend
    DataL <-->|"HTTPS REST APIs (JSON, Bearer JWT)"| Sec
    UI -->|"checkout"| Pay
    Svc -->|"alerts"| Email
    DataL -->|"export"| Docs
