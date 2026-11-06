## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="1098" height="807" alt="exp 1 A image" src="https://github.com/user-attachments/assets/7a7f377f-e1e2-462c-9e5b-89b48625b373" />


### Entities and Attributes
<img width="1800" height="1279" alt="exp 1 A en and re img" src="https://github.com/user-attachments/assets/2c1ac798-638f-4b8a-b2ce-d2eadd0c89dd" />

### Relationships and Constraints

<img width="1800" height="1185" alt="exp 1 A re and co img" src="https://github.com/user-attachments/assets/6535e39d-e076-467c-aed8-33282d21ba3a" />

### Assumptions
- Each member has a unique Member ID.
- Members register for fitness programs and memberships.
- Payments and attendance details are recorded for each member.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="1278" height="812" alt="exp 1 B image" src="https://github.com/user-attachments/assets/c1c5f823-edc9-4420-b5d4-f639b69383aa" />


### Entities and Attributes

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/af541b3f-93e6-4acb-b981-535c0ae0ed4e" />


### Relationships and Constraints

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/45d445f6-bb7d-4880-ba3d-e5570a79456a" />


### Assumptions
- Each member has a unique Member ID.
- Each book has a unique Book ID.
- Members can register for multiple library events.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="1297" height="820" alt="exp 1 C image" src="https://github.com/user-attachments/assets/e8b9f381-d1dc-43de-9d9b-bd2a8bd69b5c" />


### Entities and Attributes

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/582cb90d-8fd7-4fa1-85bd-125bb6bf6d4f" />


### Relationships and Constraints

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b062d15f-c6c7-459e-9fa7-d8679e9cb775" />


### Assumptions
- Each customer has a unique Customer ID.
- Each reservation is assigned to a table.
- Each order is handled by a staff member.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
