# Flight & Passenger Manager — Product Requirements Document (PRD)

## 1. Document Control

| Field            | Description                |
| :--------------- | -------------------------- |
| **Project Name** | Flight & Passenger Manager |
| **Version**      | 1.0                        |
| **Date**         | November 2025              |
| **Prepared By**  | SB                         |
| **Reviewed By**  | —                          |
| **Status**       | Draft / Active Development |

---

## 2. Purpose and Goals

### 2.1 Purpose

The **Flight & Passenger Manager** is a Django-based web application designed to manage **flights**, **airports**, and **passengers** for a small airline or training simulation environment.
It will enable users (passengers) to browse and book flights, while allowing administrators to manage flight schedules, passenger information, and bookings efficiently through both a web interface and Django’s admin dashboard.

### 2.2 Goals

* Provide a user-friendly system for flight and passenger management.
* Enable booking operations and flight detail tracking.
* Offer a robust backend built with Django’s ORM and admin interface.
* Demonstrate key Django capabilities (models, views, authentication, templates).
* Serve as a portfolio-level project for showcasing full-stack web development proficiency.

---

## 3. Product Scope

### 3.1 In-Scope

| Category                 | Description                                                                                    |
| :----------------------- | ---------------------------------------------------------------------------------------------- |
| **Flight Management**    | Create, read, update, delete (CRUD) flights with origin, destination, times, and duration.     |
| **Passenger Management** | Maintain passenger profiles and associate them with flights.                                   |
| **Booking System**       | Book and unbook passengers on flights; enforce constraints (e.g., no duplicates, seat limits). |
| **Admin Dashboard**      | Manage airports, flights, and passengers via Django Admin.                                     |
| **User Interface**       | Web-based UI for browsing flights and managing bookings.                                       |
| **Authentication**       | Login/logout for authorized users (passengers and staff).                                      |
| **Database**             | Relational schema with many-to-many relationship between passengers and flights.               |

### 3.2 Out-of-Scope (MVP)

| Feature                     | Rationale                |
| :-------------------------- | ------------------------ |
| Payment processing          | Out of project scope.    |
| Real-time seat tracking     | Future enhancement.      |
| Third-party API integration | Optional “stretch” goal. |
| Mobile app or PWA           | Focus on web MVP first.  |

---

## 4. Target Users

| User Type                       | Description                                                | Key Actions                                           |
| :------------------------------ | ---------------------------------------------------------- | ----------------------------------------------------- |
| **Administrator**               | Manages the system via Django admin or internal web pages. | Add/edit flights, manage passengers, assign bookings. |
| **Passenger (Registered User)** | Views available flights and manages personal bookings.     | Browse flights, book/cancel seats, view history.      |
| **Visitor (Anonymous User)**    | Public viewer without login.                               | View flights and flight details (read-only).          |

---

## 5. User Stories

### Administrator

1. As an admin, I can **create and edit airports** so that I can maintain available routes.
2. As an admin, I can **add flights** and set origin, destination, and time.
3. As an admin, I can **assign passengers** to flights from the admin panel.
4. As an admin, I can **view all bookings** for a specific flight.

### Passenger

1. As a passenger, I can **register and log in** to manage my bookings.
2. As a passenger, I can **browse flights** and view details.
3. As a passenger, I can **book myself on a flight** if seats are available.
4. As a passenger, I can **cancel a booking** if I change my plans.
5. As a passenger, I can **view all my bookings** on my profile page.

### Visitor

1. As a visitor, I can **see the list of all flights** to decide whether to register.
2. As a visitor, I cannot modify bookings or access passenger data.

---

## 6. Functional Requirements

| ID   | Requirement                                                                    | Priority |
| :--- | ------------------------------------------------------------------------------ | -------- |
| FR1  | The system shall allow admin users to create, update, and delete airports.     | High     |
| FR2  | The system shall allow admin users to create, update, and delete flights.      | High     |
| FR3  | The system shall allow admin users to add and remove passengers.               | High     |
| FR4  | The system shall allow passengers to register, log in, and log out.            | High     |
| FR5  | The system shall allow logged-in passengers to book themselves onto a flight.  | High     |
| FR6  | The system shall prevent duplicate bookings for the same passenger and flight. | High     |
| FR7  | The system shall display a list of all flights and their details.              | High     |
| FR8  | The system shall display passengers currently booked on a selected flight.     | Medium   |
| FR9  | The system shall optionally enforce seat capacity limits on each flight.       | Medium   |
| FR10 | The system shall support a booking cancellation function.                      | Medium   |
| FR11 | The system shall restrict certain actions (e.g., booking) to logged-in users.  | High     |
| FR12 | The system shall provide an admin interface for managing data.                 | High     |
| FR13 | The system shall provide input validation and display user-friendly errors.    | Medium   |
| FR14 | The system shall use Django’s CSRF protection on all forms.                    | High     |
| FR15 | The system shall log timestamps for each booking.                              | Low      |

---

## 7. Non-Functional Requirements

| ID   | Requirement         | Description                                                 |
| :--- | ------------------- | ----------------------------------------------------------- |
| NFR1 | **Security**        | Use Django authentication and CSRF protection.              |
| NFR2 | **Performance**     | Should handle 100+ simultaneous bookings efficiently.       |
| NFR3 | **Scalability**     | Database should be normalized for growth (future airlines). |
| NFR4 | **Usability**       | Simple and intuitive interface for all users.               |
| NFR5 | **Maintainability** | Code must follow Django conventions and modular design.     |
| NFR6 | **Portability**     | Should run locally or in Docker / cloud environments.       |
| NFR7 | **Documentation**   | README and code comments must clearly describe usage.       |

---

## 8. System Architecture

### 8.1 Technology Stack

| Layer          | Technology                                                 |
| :------------- | ---------------------------------------------------------- |
| Framework      | Django 5.x                                                 |
| Language       | Python 3.14                                                |
| Database       | SQLite (for development), PostgreSQL (optional production) |
| Frontend       | Django Templates (HTML, CSS, JS, Bootstrap)                |
| Authentication | Django’s built-in auth system                              |
| Optional APIs  | Django REST Framework                                      |
| Hosting        | Localhost / Docker                                         |

### 8.2 Logical Architecture

```
User Interface (Templates + Forms)
        ↓
Views (Business Logic)
        ↓
Models (ORM)
        ↓
Database (SQLite / PostgreSQL)
```

---

## 9. Data Model Summary

| Model                    | Key Fields                                                                 | Relationships                              |
| :----------------------- | -------------------------------------------------------------------------- | ------------------------------------------ |
| **Airport**              | code, city, name                                                           | —                                          |
| **Flight**               | origin, destination, duration, departure_time, arrival_time, seat_capacity | FK to Airport (origin & destination)       |
| **Passenger**            | first_name, last_name, email, user                                         | ManyToMany with Flight                     |
| **Booking** *(optional)* | flight, passenger, seat_number, booked_at                                  | Through model between Passenger and Flight |

---

## 10. UI & Navigation Flow

**Public pages:**

* `/` → redirects to `/flights/`
* `/flights/` → list of all flights
* `/flights/<id>/` → flight detail view with passenger list

**User pages:**

* `/register/` → passenger signup
* `/login/` → login
* `/logout/` → logout
* `/myflights/` → list of bookings

**Admin:**

* `/admin/` → Django admin panel

---

## 11. Success Metrics

| Metric           | Target                                                      |
| :--------------- | ----------------------------------------------------------- |
| ✅ MVP completion | All core features implemented and functional                |
| 🧩 Usability     | Users can book and cancel flights without confusion         |
| ⚙️ Reliability   | <1% booking error rate during testing                       |
| 💡 Performance   | Page load < 2 seconds locally                               |
| 🧱 Code quality  | Passes `flake8` and Django checks with no critical warnings |
| 📘 Documentation | README and PRD are complete and accurate                    |

---

## 12. Milestones & Timeline

| Phase  | Deliverable                                          | Duration |
| :----- | ---------------------------------------------------- | -------- |
| Week 1 | Project setup, models, migrations, admin integration | 3–4 days |
| Week 2 | Flight list & detail views, templates, booking form  | 4 days   |
| Week 3 | Authentication, user flows, passenger booking logic  | 4 days   |
| Week 4 | Testing, documentation, and personal touch feature   | 5 days   |
| —      | **Total Duration:** ~4 weeks                         |          |

### Project Timeline


Week | Tasks and Milestones                     | Deliverables
------------------------------------------------|-------------------------------------------
1    | Project setup & database modeling        | * Django project initialized, models defined, migrations applied. \
     |                                          | * Admin integration complete. 
2    | Flight list/detail views & templates     | * User-facing views for flight browsing. \
     |                                          | * Templates for flight lists and details. \
     |                                          | * Basic CSS/Bootstrap styling.
3    | User authentication & booking logic      | * Registration, login/logout, passenger booking logic. \
     |                                          | * Validation for duplicate bookings. 
4    | Testing & documentation                  | * Unit and integration tests. \
     |                                          | * Completed README and PRD documentation. \
     |                                          | * Optional stretch features (e.g. REST API).


 
```mermaid
gantt
    title Flight & Passenger Manager Project Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1: Initialization
    Project setup & DB modeling     :done,    p1, 2025-11-03, 4d
    Admin interface integration     :active,  p2, after p1, 1d

    section Phase 2: Core Views & Templates
    Flight list/detail views        :p3, 2025-11-10, 4d
    Template styling (Bootstrap)    :p4, after p3, 2d

    section Phase 3: Authentication & Booking
    User auth implementation        :p5, 2025-11-17, 4d
    Booking logic & validation      :p6, after p5, 2d

    section Phase 4: Testing & Documentation
    Unit & integration tests        :p7, 2025-11-24, 3d
    Documentation & final polish    :p8, after p7, 3d
```

### Timeline Summary

| Phase                                  | Key Activities                                   | Duration |
| :------------------------------------- | ------------------------------------------------ | -------- |
| **Phase 1: Initialization**            | Django setup, model definitions, migrations      | 3–4 days |
| **Phase 2: Core Views & Templates**    | Build flight and passenger views, link templates | 4 days   |
| **Phase 3: Authentication & Bookings** | Add user login and flight booking system         | 4 days   |
| **Phase 4: Testing & Polish**          | Conduct QA, add documentation, finalize MVP      | 5 days   |

**Total Project Duration:** ≈ 4 weeks



---

## 13. Risks & Mitigation

| Risk                           | Impact | Mitigation                                           |
| :----------------------------- | ------ | ---------------------------------------------------- |
| Database migration errors      | Medium | Use `makemigrations` frequently and keep backups     |
| Data inconsistency in bookings | High   | Use Django’s validation and unique constraints       |
| Authentication misuse          | High   | Use Django auth middleware and permission decorators |
| UI complexity                  | Medium | Start with basic templates; add features iteratively |
| Scope creep                    | High   | Freeze MVP scope after week 1                        |

---

## 14. Future Enhancements (Post-MVP)

* Flight search by date and airport.
* REST API for mobile or third-party integration.
* Email notifications.
* Analytics dashboard for flight utilization.
* Real-time booking availability (via Django Channels).
* CSV import/export for flight schedules.

---

## 15. Approval

| Name        | Role              | Signature | Date |
| :---------- | ----------------- | --------- | ---- |
| SB          | Developer / Owner | —         | —    |
| Reviewer    | —                 | —         | —    |
