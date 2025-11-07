# Project Specification

## 1. Project Overview

The **Flight & Passenger Manager** is a Django web application for managing flights, airports, passengers, and bookings.
It provides:

* Administrative tools for airline staff to manage flight schedules, airports, and passengers.
* Public interfaces for viewing flights and booking passengers onto flights.
* A robust data model with relationships and validation.
* (Optionally) a REST API for integration with other systems.

---

## 2. Objectives

By completing this project, you will:

* Learn how to design and implement relational data models in Django.
* Use Django’s ORM, views, URL routing, templates, and admin interface.
* Implement CRUD operations and user authentication.
* Create a web interface for users to browse flights and make bookings.
* (Optional) Implement advanced features like seat capacity, search, and analytics.

---

## 3. Functional Requirements

### 3.1 User Roles

| Role               | Permissions                                                                           |
| :----------------- | ------------------------------------------------------------------------------------- |
| **Admin**          | Manage airports, flights, passengers, and bookings (via Django admin or internal UI). |
| **Passenger/User** | View flights, view flight details, book or cancel flights (if logged in).             |
| **Anonymous User** | Can browse flight list and details but cannot book.                                   |

---

### 3.2 Core Features

#### Flight Management

* View a list of all available flights.
* Each flight has:

  * Origin Airport
  * Destination Airport
  * Duration
  * Departure and Arrival times
  * Seat capacity (optional)
* Admins can create, edit, and delete flights.

#### Passenger Management

* Each passenger has:

  * First name
  * Last name
  * Email
* Passengers can be created via admin or user registration.
* Each passenger can be booked onto multiple flights.

#### Booking System

* A passenger can book onto a flight if:

  * The flight exists.
  * The passenger isn’t already booked.
  * Seats are available (if capacity limit is enabled).
* Bookings can be created or canceled by authorized users.
* Admin can see and manage all bookings.

#### Flight Details View

* Shows flight info (origin, destination, duration, departure time, etc.)
* Lists all passengers currently booked on the flight.
* Shows passengers not yet booked (for admin booking).

#### Authentication

* Login and Logout pages.
* (Optional) Passenger signup for self-registration.
* Protect booking endpoints for logged-in users.

#### Admin Interface

* Manage airports, flights, passengers, and bookings.
* Inline editing for passenger-booking relationships.
* Filtering and search by origin/destination or passenger name.

---

## 4. Advanced / Optional Features

Choose at least **one**:

* Flight seat capacity tracking.
* Flight search/filter by origin, destination, or date.
* Booking cancellation by user.
* Email notifications (e.g., booking confirmation).
* REST API (via Django REST Framework).
* Dashboard analytics (e.g., busiest routes, flight occupancy).
* CSV export/import for data.
* Real-time updates (via WebSockets/Channels).
* Integration with Google Maps API for visualizing flight routes.

---

## 5. System Design

### 5.1 Data Model Diagram

```
Airport (1) ───< (∞) Flight (∞) >─── (∞) Passenger
                     |
                     |
                  Booking (optional through model)
```

### 5.2 Database Schema

#### **Airport**

| Field  | Type           | Description              |
| :----- | -------------- | ------------------------ |
| `id`   | Integer (auto) | Primary Key              |
| `code` | CharField(3)   | Airport code (e.g., JFK) |
| `city` | CharField(64)  | Airport city             |
| `name` | CharField(128) | Full name (optional)     |

#### **Flight**

| Field            | Type                             | Description         |
| :--------------- | -------------------------------- | ------------------- |
| `id`             | Integer (auto)                   | Primary Key         |
| `origin`         | ForeignKey(Airport)              | Origin airport      |
| `destination`    | ForeignKey(Airport)              | Destination airport |
| `duration`       | IntegerField                     | Duration in minutes |
| `departure_time` | DateTimeField                    | Departure           |
| `arrival_time`   | DateTimeField                    | Arrival             |
| `seat_capacity`  | IntegerField                     | Optional            |
| `created_at`     | DateTimeField(auto_now_add=True) |                     |

#### **Passenger**

| Field        | Type                           | Description                  |
| :----------- | ------------------------------ | ---------------------------- |
| `id`         | Integer (auto)                 | Primary Key                  |
| `first_name` | CharField(64)                  | Passenger first name         |
| `last_name`  | CharField(64)                  | Passenger last name          |
| `email`      | EmailField                     | Optional                     |
| `user`       | OneToOneField(User, null=True) | Optional link to Django User |

#### **Booking** (optional “through” table)

| Field         | Type                                   | Description |
| :------------ | -------------------------------------- | ----------- |
| `id`          | Integer (auto)                         | Primary Key |
| `passenger`   | ForeignKey(Passenger)                  |             |
| `flight`      | ForeignKey(Flight)                     |             |
| `seat_number` | CharField(5, null=True)                | Optional    |
| `booked_at`   | DateTimeField(auto_now_add=True)       |             |
| `status`      | CharField(choices: CONFIRMED/CANCELED) |             |

**Relationship**:
`Passenger` ↔ `Flight` is Many-to-Many (either direct or via Booking).

---

## 6. URL Endpoints

| Endpoint                    | Method   | Description                                      |
| :-------------------------- | -------- | ------------------------------------------------ |
| `/`                         | GET      | Home page (redirect to `/flights/`)              |
| `/flights/`                 | GET      | List all flights                                 |
| `/flights/<int:id>/`        | GET      | Show flight details                              |
| `/flights/<int:id>/book/`   | POST     | Add booking for current user or chosen passenger |
| `/flights/<int:id>/cancel/` | POST     | Cancel booking                                   |
| `/passengers/`              | GET      | List all passengers (admin only)                 |
| `/passengers/<int:id>/`     | GET      | Show passenger details and their flights         |
| `/login/`                   | GET/POST | User login                                       |
| `/logout/`                  | GET      | User logout                                      |
| `/register/`                | GET/POST | Passenger self-registration (optional)           |
| `/admin/`                   | -        | Django admin dashboard                           |

---

## 7. User Stories

### Admin

* “As an admin, I want to add new airports and flights so that I can maintain the flight schedule.”
* “As an admin, I want to view all passengers booked on a given flight.”
* “As an admin, I want to book passengers onto flights manually.”

### Passenger

* “As a passenger, I want to view all available flights.”
* “As a passenger, I want to see details for a specific flight.”
* “As a passenger, I want to book myself onto a flight.”
* “As a passenger, I want to see a list of all my bookings.”
* “As a passenger, I want to cancel a booking if my plans change.”

### Visitor

* “As a visitor, I want to browse flight information without logging in.”

---

## 8. Views & Templates

| View               | Template                 | Description                                    |
| :----------------- | ------------------------ | ---------------------------------------------- |
| `index`            | `flights/index.html`     | List all flights                               |
| `flight_detail`    | `flights/detail.html`    | Flight info + booked passengers + booking form |
| `book_flight`      | —                        | Handles booking POST                           |
| `cancel_booking`   | —                        | Handles booking cancellation                   |
| `passenger_detail` | `passengers/detail.html` | Passenger’s info + their flights               |
| `login_view`       | `users/login.html`       | Login form                                     |
| `register_view`    | `users/register.html`    | Signup form                                    |
| `logout_view`      | —                        | Log out and redirect                           |

---

## 9. Admin Interface

* Manage all models (`Airport`, `Flight`, `Passenger`, `Booking`).
* Inline editing: show bookings within `FlightAdmin` and/or `PassengerAdmin`.
* Search by name, code, or ID.
* Filters for origin/destination in `FlightAdmin`.

---

## 10. Authentication Flow

* Use Django’s built-in auth system.
* `Passenger` model may link to `User` model via `OneToOneField`.
* Public (anonymous) access for viewing flights only.
* Authenticated users can book/cancel flights.

---

## 11. Error Handling

| Condition                        | Response                  |
| :------------------------------- | ------------------------- |
| Flight ID not found              | Return `404` page         |
| Invalid booking (already booked) | Show friendly message     |
| Flight full (if capacity used)   | Show “No seats available” |
| Not authenticated                | Redirect to login page    |
| Missing or invalid form data     | Show validation errors    |

---

## 12. Optional API Endpoints (if implementing REST)

| Endpoint                      | Method    | Description                |
| :---------------------------- | --------- | -------------------------- |
| `/api/flights/`               | GET       | List all flights           |
| `/api/flights/<id>/`          | GET       | Flight details             |
| `/api/flights/<id>/bookings/` | GET       | List all passengers booked |
| `/api/passengers/`            | GET       | List passengers            |
| `/api/bookings/`              | POST      | Create booking             |
| `/api/bookings/<id>/cancel/`  | PUT/PATCH | Cancel booking             |

---

## 13. Extra Feature Examples

You may pick one or more for your final project:

* **Capacity tracking:** Flight has limited seats, booking closes when full.
* **Flight search:** Filter flights by date, origin, destination.
* **Booking history:** Show user’s bookings with date/time and status.
* **Email alerts:** Send confirmation or cancellation notices.
* **Analytics dashboard:** Charts showing flight utilization, busiest routes.
* **REST API:** For mobile or external integrations.
* **CSV Export:** Allow admin to export passenger or booking data.
* **Map Integration:** Show origin–destination routes on a map.

---

## 14. Deliverables

* Django project source code.
* `requirements.txt` file with dependencies.
* Database migrations.
* Templates, static files (CSS, JS, etc.).
* Admin setup with at least sample data.
* README including:

  * Setup instructions.
  * App structure.
  * Description of implemented features.
  * Explanation of your “personal touch.”

---

## 15. Suggested Folder Structure

```
flightmanager/
├── flightmanager/          # project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── flights/                # main app
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── templates/flights/
│   │   ├── index.html
│   │   └── detail.html
│   └── static/flights/
│
├── users/ (optional)
│   ├── views.py
│   ├── urls.py
│   ├── templates/users/
│   │   ├── login.html
│   │   └── register.html
│
├── manage.py
└── requirements.txt
```

---

## 16. Evaluation Criteria

| Category            | Description                                 |
| :------------------ | ------------------------------------------- |
| **Functionality**   | Core features work as intended              |
| **Correctness**     | No major bugs or logic errors               |
| **Code Quality**    | Clean, readable, follows Django conventions |
| **UI/UX**           | Templates are clear and easy to use         |
| **Database Design** | Relationships correctly implemented         |
| **Authentication**  | Works securely                              |
| **Documentation**   | Clear README and comments                   |
| **Personal Touch**  | At least one creative enhancement           |

