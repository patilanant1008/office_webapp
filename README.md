Prompt: UPS & Battery Post-Sales Service Tracker (Internal Tool)
This application is an internal web tool designed to manage the sale, installation, and recurring scheduled maintenance of Uninterruptible Power Supply (UPS) systems and associated batteries.
1. Project Goal
To create a secure, authenticated web application that allows authorized employees and owners to log sales, automatically track future service dates (6 months, 12 months, etc.), and efficiently search/filter the installed base to manage post-sale obligations.
2. User Roles and Security (Mandatory Requirement)
The system must be protected by an authentication mechanism and use role-based access control.
Role
Access Level
Permissions
Owner (Admin)
Full Access
View, Create, Edit, Delete all customer records and service logs. Can manage and provision Employee accounts. Access to all dashboards and reports.
Employee (Standard)
Standard Access
View, Create, Edit, Delete customer records and service logs they are assigned to (or all if assignments aren't implemented). Cannot manage user accounts.

3. Core Features
A. Customer and Sale Entry (CRUD)
The application must allow the creation of a new Sales/Installation Record containing all necessary product and customer information.
B. Service Scheduling and Tracking
Automatic Calculation: Upon logging a new sale (with the Date of Sale), the system must automatically calculate and store the dates for the first three scheduled services:
6-Month Service Date
12-Month Service Date (Annual)
18-Month Service Date
Service Logging: When a service is completed, an employee must be able to log the service by specifying:
Date of Service
Technician Name
Detailed Notes on work performed (e.g., battery health check, load testing results).
The system must then calculate and update the Next Scheduled Service Date (e.g., if a 12-month service is done, the next one is 6 months later, making it the 18-month mark from the original sale date).
C. Search and Filtering (Critical Requirement)
The application must feature a robust search interface accessible from the main dashboard. Users must be able to instantly search/filter records by:
Customer Name (Full-text search)
UPS Model / Serial Number
Next Scheduled Service Date (Filter by Date Range, e.g., "Due in the next 30 days" or "Overdue")
D. Dashboard and Reporting
The homepage should provide a high-level overview with widgets, including:
Count of Overdue Services (Service Date is in the past).
List of Upcoming Services (Due in the next 7 days).
Total Active Customers/Installations.
4. Data Structure
The primary data entity is the Sales/Installation Record. Each record must contain at least the following fields:
Field Name
Type
Notes
CustomerName
String
The main point of contact or company name.
CustomerContact
String
Phone number and/or Email.
InstallationAddress
String
Full physical address for service visits.
UPSModel
String
e.g., "UPS Pro 3000"
UPSSerialNumber
String
Unique identifier for the equipment.
BatteryConfiguration
String
e.g., "4x12V 100Ah"
DateOfSale
Date
The start date for all service calculations.
WarrantyPeriodMonths
Number
e.g., 24 or 36.
NextScheduledService
Date
The next upcoming service date.
ServiceHistory
Array/Map
A collection of logged service events (Date, Notes, Technician).


