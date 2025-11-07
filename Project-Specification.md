# Project Specification

## 1. Project Overview

The **Flight & Passenger Manager** is a Django web application for managing flights, airports, passengers, and bookings.
It provides:

* Administrative tools for airline staff to manage flight schedules, airports, and passengers.
* Public interfaces for users to view flights, register, log in, and book seats.
* A personalized user experience with profiles and seat preferences.
* A data-driven dashboard for viewing booking statistics.

---

## 2. Objectives

By completing this project, you will:

* Learn how to design and implement relational data models in Django.
* Use Django’s ORM, views, URL routing, templates, and admin interface.
* Implement CRUD operations and user authentication.
* Create a web interface for users to browse flights and make bookings.
* Implement advanced features like real-time seat selection, search, and analytics.

---

## 3. Functional Requirements

### 3.1 User Roles

| Role               | Permissions                                                                           |
| :----------------- | ------------------------------------------------------------------------------------- |
| **Admin**          | Manage airports, flights, passengers, and bookings (via Django admin). |
| **Passenger/User** | View flights, search, view flight details, book/cancel flights, manage profile.       |
| **Anonymous User** | Can browse flight list and details but cannot book.                                   |

---

### 3.2 Core Features

#### Flight Management

* View a list of all available flights.
* Search and filter flights by origin, destination, and departure date.
* Each flight has:
  * Origin Airport
  * Destination Airport
  * Duration
  * Departure and Arrival times
  * Seat capacity
* Admins can create, edit, and delete flights.

#### Passenger Management

* Each passenger has:
  * First name
  * Last name
  * Email
  * Seat preference (Aisle, Window, Middle)
* Passengers are created automatically upon user registration.
* Each passenger can be booked onto multiple flights.

#### Booking System

* A user can book a seat on a flight if:
  * They are logged in.
  * The flight is not in the past.
  * The flight is not full.
  * They have not already booked on that flight.
* Users can select a specific seat from a real-time seat map.
* Bookings can be canceled by the user via a confirmation modal.

#### User-Specific Features

* **My Flights**: A page for users to view their upcoming and past bookings.
* **My Profile**: A page for users to update their name and seat preference.
* **Dashboard**: A page displaying booking statistics, including popular routes and booking trends.

#### Admin Interface

* Manage airports, flights, passengers, and bookings.
* Inline editing for passenger-booking relationships.
* Filtering and search by origin/destination or passenger name.

---

## 4. System Design

### 4.1 Data Model Diagram

```mermaid
erDiagram
    AIRPORT ||--o{ FLIGHT : "origin"
    AIRPORT ||--o{ FLIGHT : "destination"
    FLIGHT ||--o{ BOOKING : "has"
    PASSENGER ||--o{ BOOKING : "makes"
    USER ||--o| PASSENGER : "links to"

    AIRPORT {
        string code PK "3-letter IATA"
        string city
        string name
    }

    FLIGHT {
        int id PK
        int origin_id FK
        int destination_id FK
        datetime departure_time
        datetime arrival_time
        int duration "minutes"
        int seat_capacity
    }

    PASSENGER {
        int id PK
        string first_name
        string last_name
        string email
        int user_id FK "nullable"
        string seat_preference "nullable"
    }

    BOOKING {
        int id PK
        int flight_id FK
        int passenger_id FK
        string seat_number "nullable"
        datetime booked_at
    }

    USER {
        int id PK
        string username
        string email
        string password_hash
    }
```

### 4.2 Database Schema

#### **Airport**

| Field  | Type           | Description              |
| :----- | -------------- | ------------------------ |
| `id`   | Integer (auto) | Primary Key              |
| `code` | CharField(3)   | Airport code (e.g., JFK) |
| `city` | CharField(64)  | Airport city             |
| `name` | CharField(128) | Full name of the airport |

#### **Flight**

| Field            | Type                             | Description         |
| :--------------- | -------------------------------- | ------------------- |
| `id`             | Integer (auto)                   | Primary Key         |
| `origin`         | ForeignKey(Airport)              | Origin airport      |
| `destination`    | ForeignKey(Airport)              | Destination airport |
| `duration`       | IntegerField                     | Duration in minutes |
| `departure_time` | DateTimeField                    | Departure           |
| `arrival_time`   | DateTimeField                    | Arrival             |
| `seat_capacity`  | IntegerField                     | Total seats         |

#### **Passenger**

| Field             | Type                           | Description                  |
| :---------------- | ------------------------------ | ---------------------------- |
| `id`              | Integer (auto)                 | Primary Key                  |
| `user`            | OneToOneField(User, null=True) | Link to Django User          |
| `first_name`      | CharField(64)                  | Passenger's first name       |
| `last_name`       | CharField(64)                  | Passenger's last name        |
| `email`           | EmailField                     | Passenger's email (unique)   |
| `seat_preference` | CharField(1, null=True)        | 'A', 'W', or 'M'             |

#### **Booking**

| Field         | Type                                   | Description |
| :------------ | -------------------------------------- | ----------- |
| `id`          | Integer (auto)                         | Primary Key |
| `flight`      | ForeignKey(Flight)                     |             |
| `passenger`   | ForeignKey(Passenger)                  |             |
| `seat_number` | CharField(4, null=True)                | e.g., "12A" |
| `booked_at`   | DateTimeField(auto_now_add=True)       |             |

---

## 5. URL Endpoints

| Endpoint                       | Method   | Description                                      |
| :----------------------------- | -------- | ------------------------------------------------ |
| `/`                            | GET      | Home page (redirect to `/flights/`)              |
| `/flights/`                    | GET      | List all flights and handle flight searches      |
| `/flights/<int:flight_id>/`    | GET      | Show flight details and seat map                 |
| `/flights/<int:flight_id>/book/` | POST     | Book a selected seat on a flight                 |
| `/flights/<int:flight_id>/unbook/`| POST     | Cancel a booking on a flight                   |
| `/register/`                   | GET/POST | User registration                                |
| `/login/`                      | GET/POST | User login                                       |
| `/logout/`                     | POST     | User logout                                      |
| `/myflights/`                  | GET      | View the current user's bookings                 |
| `/profile/`                    | GET/POST | View and update the user's profile               |
| `/dashboard/`                  | GET      | View booking statistics and dashboard            |
| `/admin/`                      | -        | Django admin dashboard                           |

---

## 6. Views & Templates

| View            | Template                    | Description                                    |
| :-------------- | --------------------------- | ---------------------------------------------- |
| `index`         | `flights/index.html`        | List all flights and display search form       |
| `flight_detail` | `flights/flight_detail.html`| Flight info, passenger list, and seat map      |
| `book_flight`   | —                           | Handles booking POST request                   |
| `unbook_flight` | —                           | Handles booking cancellation POST request      |
| `register`      | `flights/register.html`     | User registration form                         |
| `login_view`    | `flights/login.html`        | User login form                                |
| `logout_view`   | —                           | Logs out the user and redirects                |
| `my_flights`    | `flights/my_flights.html`   | Lists the user's upcoming and past flights     |
| `profile`       | `flights/profile.html`      | Displays form to update user profile           |
| `dashboard`     | `flights/dashboard.html`    | Displays booking statistics and charts         |

---

## 7. Project Structure

```
flight_manager/
├── airline/                # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── flights/                # Main app
│   ├── migrations/
│   ├── static/flights/
│   │   └── styles.css
│   ├── templates/flights/
│   │   ├── layout.html
│   │   ├── index.html
│   │   ├── flight_detail.html
│   │   ├── my_flights.html
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   └── profile.html
│   ├── fixtures/
│   │   └── initial_data.json
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── .gitignore
├── db.sqlite3
├── manage.py
└── requirements.txt
```
