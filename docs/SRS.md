# Smart Student Canteen Pre-Ordering System

Software Requirements Specification

Wollo University, Kombolcha Institute of Technology, Department of Software Engineering
Course: Software Engineering Tools and Practice (SEng5331), Year III Semester I, Section A
Instructor: Girmay A.

| Team member | ID |
| --- | --- |
| Samuel Alemu | 4939/17 |
| Ibtisam Kedir | 0349/17 |
| Remla Wondesen | 0544/17 |
| Betelhem Kassaye | 3709/17 |

## 1. Introduction

### 1.1 Purpose

This document lists the actors, requirements and rules of the Smart Student Canteen Pre-Ordering System. We will use it to draw the UML diagrams in Enterprise Architect, generate the Java classes and write the JUnit tests. Every requirement has an ID so the diagrams, code and tests can refer back to it.

### 1.2 Problem

At lunch and dinner the university canteen is crowded and the queues are long. Students lose study and rest time while waiting. Staff are overloaded and mix up orders. The manager cannot tell in advance how much food to prepare.

### 1.3 What the system does

The system is a web application. A student browses the menu, orders a meal in advance and gets a unique token (or QR code). The student shows the token at the counter and takes the food without standing in a queue. Canteen staff handle the incoming orders. The admin manages the menu, the users, the settings and the reports.

Not included in this version: a native mobile app, food delivery, ratings and reviews, and more than one canteen.

### 1.4 Priority scale

- H (High): the system cannot work without it
- M (Medium): important, should be included
- L (Low): nice to have, do it if time allows

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| Student | Primary | Browses the menu, places pre-orders and picks up food with a token |
| Canteen Staff | Primary | Sees incoming orders, prepares them, checks tokens and updates the order status |
| Admin / Manager | Primary | Manages the menu, users, settings and reports. Can also do everything Staff can do |
| Notification Service | Secondary (external) | Sends SMS or email notifications to students |
| Payment Gateway | Secondary (external, optional) | Online payment, for example Telebirr. Only if time allows |

## 3. Functional Requirements

"All" means Student, Staff and Admin.

### 3.1 Account and Authentication

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-01 | The system shall allow a student to register with name, student ID, email or phone, and password. | Student | H |
| FR-02 | The system shall check that the student ID and email are unique and not already registered. | Student | H |
| FR-03 | The system shall allow users to log in with their credentials. | Student, Staff, Admin | H |
| FR-04 | The system shall store passwords only in hashed form. | System | H |
| FR-05 | The system shall show only the pages and functions allowed for the user's role. | System | H |
| FR-06 | The system shall allow users to log out. | All | H |
| FR-07 | The system shall allow users to change their password. | All | M |
| FR-08 | The system shall allow users to reset a forgotten password. | All | L |
| FR-09 | The system shall allow a student to view and edit their profile (name, phone). | Student | L |
| FR-51 | The system shall end a session after 30 minutes of inactivity. | System | M |
| FR-52 | The system shall lock login for 15 minutes after 5 failed attempts in a row. | System | M |

### 3.2 Menu Browsing

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-10 | The system shall display menu items with name, price, description and image. | Student | H |
| FR-11 | The system shall group menu items by category (for example breakfast, lunch, drinks). | Student | M |
| FR-12 | The system shall highlight the daily specials. | Student | M |
| FR-13 | The system shall mark unavailable items and not allow them to be ordered. | Student | H |
| FR-14 | The system shall allow a student to search for a menu item by name. | Student | L |

### 3.3 Cart Management

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-15 | The system shall allow a student to add an item to the cart. | Student | H |
| FR-16 | The system shall allow a student to increase or decrease the quantity of an item in the cart. | Student | H |
| FR-17 | The system shall allow a student to remove an item from the cart. | Student | H |
| FR-18 | The system shall calculate the cart total automatically. | System | H |

### 3.4 Order Placement

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-19 | The system shall allow a student to review the cart and submit a pre-order. | Student | H |
| FR-20 | The system shall check that every item is still available before accepting the order. | System | H |
| FR-21 | The system shall allow a student to choose a pick-up time. | Student | M |
| FR-22 | The system shall allow a student to add a note to an order (for example "no chili"). | Student | L |
| FR-23 | The system shall allow a student to cancel an order while its status is Pending. | Student | M |
| FR-24 | The system shall allow a student to view their order history. | Student | M |
| FR-25 | The system shall allow a student to reorder a previous order. | Student | L |
| FR-26 | The system shall handle payment: cash at pick-up, or online through the Payment Gateway. | Student, Payment Gateway | L |
| FR-53 | The system shall refuse a pick-up time slot that is already full. | System | M |
| FR-54 | The system shall accept orders only during the canteen's ordering hours. | System | M |

### 3.5 Token Generation

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-27 | When an order is placed successfully, the system shall generate a unique token or QR code for it. | System | H |
| FR-28 | The system shall allow a student to view the token of their order. | Student | H |
| FR-29 | The system shall allow staff to verify a token shown by a student and get the matching order. | Staff | H |
| FR-30 | The system shall reject a token that was already used (one token, one use). | System | H |
| FR-55 | The system shall reject a token on any day other than the pick-up day of the order. | System | M |

### 3.6 Order Status Tracking

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-31 | The system shall show the student the current order status: Pending, Preparing, Ready for Pick-Up, Completed or Cancelled. | Student | H |
| FR-32 | The system shall update the displayed status automatically when it changes. | System | M |
| FR-33 | The system shall notify the student when the order becomes Ready for Pick-Up. | Notification Service | M |
| FR-56 | The system shall notify the student, with the reason, when staff cancel the order. | Notification Service | M |

### 3.7 Staff Order Management

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-34 | The system shall show staff the incoming orders in order of arrival (first come, first served). | Staff | H |
| FR-35 | The system shall allow staff to view order details (items, quantities, notes). | Staff | H |
| FR-36 | The system shall allow staff to update the order status in sequence: Pending, Preparing, Ready for Pick-Up, Completed. | Staff | H |
| FR-37 | The system shall prevent out-of-sequence status changes (for example Pending directly to Completed). | System | M |
| FR-38 | The system shall allow staff to cancel an order and give a reason (for example the food ran out). | Staff | M |
| FR-39 | The system shall allow staff to mark an item as available or unavailable. | Staff | M |
| FR-57 | The system shall allow staff to filter orders by status. | Staff | L |

### 3.8 Menu and Canteen Management

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-40 | The system shall allow the admin to add a new menu item (name, price, category, description, image). | Admin | H |
| FR-41 | The system shall allow the admin to edit a menu item. | Admin | H |
| FR-42 | The system shall allow the admin to delete or disable a menu item. | Admin | H |
| FR-43 | The system shall allow the admin to select the daily specials. | Admin | M |
| FR-44 | The system shall allow the admin to manage categories. | Admin | L |
| FR-58 | The system shall allow the admin to set a daily quantity for an item and mark it unavailable when it is sold out. | Admin | L |
| FR-59 | The system shall allow the admin to set the ordering hours, the pick-up slot length and how many orders one slot can take. | Admin | M |

### 3.9 User Management

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-45 | The system shall allow the admin to create staff accounts. | Admin | H |
| FR-46 | The system shall allow the admin to deactivate or activate a user account. | Admin | M |
| FR-47 | The system shall allow the admin to view the list of users. | Admin | M |

### 3.10 Reports

| ID | Requirement | Actor | Priority |
| --- | --- | --- | --- |
| FR-48 | The system shall show the admin the number of orders and the total revenue per day. | Admin | M |
| FR-49 | The system shall show the admin the most popular menu items. | Admin | M |
| FR-50 | The system shall show the admin the number of orders per hour (peak hours) to help forecast demand. | Admin | L |

## 4. Business Rules

These rules decide the branches in the activity and sequence diagrams.

| ID | Rule |
| --- | --- |
| BR-01 | Every order has a unique token, and a token can be used only once. |
| BR-02 | Order status follows this sequence: Pending, Preparing, Ready for Pick-Up, Completed. An order can be Cancelled at any stage before Completed. |
| BR-03 | A student can cancel an order only while it is Pending. Staff can cancel an order at any stage before Completed, with a reason. |
| BR-04 | An empty cart cannot be submitted as an order. |
| BR-05 | An unavailable item cannot be added to an order. |
| BR-06 | A student must be logged in to use the ordering functions. |
| BR-07 | Only the Admin can add, edit, delete or disable menu items and manage users and settings. Staff can only manage orders and mark an item available or unavailable (FR-39). |
| BR-08 | The price of an order is fixed when it is submitted. A later price change does not change old orders. |
| BR-09 | The pick-up time must be in the future, inside the ordering hours, in a slot that is not full. |
| BR-10 | Payment is cash at pick-up by default. Online payment exists only if the Payment Gateway is implemented. |

## 5. Behaviour in Key Cases

What the system does when the input is wrong. Each of these can become a JUnit test.

- Registration with a student ID or email that already exists: show "Student ID or email is already registered" and create no account.
- Weak password (less than 8 characters, or without letters and digits): show "Password is too weak".
- Wrong login: show "ID or password is incorrect" without saying which one is wrong.
- Login of a deactivated account: show "Account is disabled, contact the administrator".
- Adding an unavailable item to the cart: show "This item is not available" and leave the cart unchanged.
- Submitting an empty cart: show "Your cart is empty".
- An item becomes unavailable before the order is submitted: do not create the order, list the unavailable items and keep the cart.
- Cancelling an order that is not Pending: show "This order can no longer be cancelled".
- Token not found, already used, from another day, or order not ready: show "Invalid token", "Token already used", "Token expired" or "Order is not ready yet".
- Out-of-sequence status change: show "Invalid status change" and keep the old status.
- The Notification Service fails: the order status still changes and the failure is written to a log.

## 6. Non-Functional Requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Pages shall load in under 3 seconds under normal load. Placing an order shall take under 2 seconds. |
| NFR-02 | Security | Passwords shall be hashed, all traffic shall use HTTPS, and access shall be role-based. A student can see only their own orders. |
| NFR-03 | Availability | The system shall be available during the canteen's operating hours. |
| NFR-04 | Usability | The interface shall work well in a mobile phone browser (screen width from 360 px). A new student shall be able to place an order without training. |
| NFR-05 | Scalability | The system shall handle many simultaneous orders at the lunch and dinner peaks. |
| NFR-06 | Data accuracy | Money amounts shall be in ETB with two decimals. An order shall be saved completely or not at all. |
| NFR-07 | Compatibility | The system shall work on the latest two versions of Chrome, Firefox, Edge and Safari. |
| NFR-08 | Maintainability | The code shall be written in Java in separate layers (model, view, controller). The UML model and the code shall be kept in sync. |
| NFR-09 | Process | All work shall go through Git branches and pull requests, business logic shall be tested with JUnit, and the build shall use Apache ANT. |

## 7. Use Cases

| ID | Use case | Actor | Requirements |
| --- | --- | --- | --- |
| UC-1 | Register | Student | FR-01, FR-02, FR-04 |
| UC-2 | Login / Logout | All | FR-03, FR-05, FR-06, FR-51, FR-52 |
| UC-3 | Manage Profile | All | FR-07, FR-08, FR-09 |
| UC-4 | View Menu | Student | FR-10 to FR-14 |
| UC-5 | Manage Cart | Student | FR-15 to FR-18 |
| UC-6 | Place Pre-Order | Student | FR-19 to FR-22, FR-26, FR-53, FR-54 |
| UC-7 | Cancel Order | Student | FR-23 |
| UC-8 | View Order History | Student | FR-24, FR-25 |
| UC-9 | Generate Token | System | FR-27, FR-28 |
| UC-10 | Track Order Status | Student | FR-31 to FR-33, FR-56 |
| UC-11 | View Incoming Orders | Staff, Admin | FR-34, FR-35, FR-57 |
| UC-12 | Verify Token | Staff, Admin | FR-29, FR-30, FR-55 |
| UC-13 | Update Order Status | Staff, Admin | FR-36 to FR-39 |
| UC-14 | Manage Menu | Admin | FR-40 to FR-44, FR-58 |
| UC-15 | Manage Users | Admin | FR-45 to FR-47 |
| UC-16 | Manage Canteen Settings | Admin | FR-59 |
| UC-17 | View Reports | Admin | FR-48 to FR-50 |

Relationships in the use case diagram:

- Place Pre-Order includes Login.
- Place Pre-Order includes Generate Token.
- Track Order Status is extended by Send Notification.
- Admin is a specialization of Staff.

Use cases we will draw as activity and sequence diagrams: Place Pre-Order, Update Order Status, Manage Menu, and Register / Login.

## 8. Candidate Classes

| Class | Key attributes | Requirements |
| --- | --- | --- |
| User (parent) | userId, name, email, passwordHash, role, isActive | FR-01 to FR-09, FR-46 |
| Student (extends User) | studentId, phone | FR-01 |
| Staff (extends User) | staffId | FR-45 |
| Admin (extends User) | adminId | FR-45 |
| MenuItem | itemId, name, price, description, imagePath, isAvailable, isSpecial, dailyQuantity | FR-10 to FR-14, FR-40 to FR-43, FR-58 |
| Category | categoryId, name | FR-11, FR-44 |
| Cart | cartId, totalPrice | FR-15 to FR-18 |
| CartItem | quantity | FR-16 |
| Order | orderId, status, totalPrice, pickupTime, note, cancelReason, createdAt | FR-19 to FR-26, FR-38 |
| OrderItem | quantity, unitPrice | FR-19 |
| Token | tokenCode, isUsed, issuedAt, validDate | FR-27 to FR-30, FR-55 |
| Notification | message, sentAt | FR-33, FR-56 |
| Report | reportId, date, totalOrders, revenue | FR-48 to FR-50 |
| CanteenSettings | orderingStart, orderingEnd, slotMinutes, slotCapacity | FR-59 |

Relationships:

- Inheritance: Student, Staff and Admin extend User.
- Composition: an Order contains OrderItems (role: lines). A Cart contains CartItems (role: items). The parts cannot exist without the whole.
- Aggregation: a Category groups MenuItems (role: items).
- Association: a Student places Orders (one to many). An Order has one Token. CartItem and OrderItem each point to one MenuItem. An Order has many Notifications.
- Dependency: Report uses Order.

For money amounts we will use BigDecimal in the Java code, because double gives rounding errors.
