# Entity Relationship Diagram (ERD)
Shows the database structure with:
* __5 main entities:__ Airport, Flight, Passenger, Booking, User
* __Relationships:__
    * Airport has one-to-many with Flight (for origin and destination)
    * Flight and Passenger have many-to-many through Booking
    * User has optional one-to-one with Passenger
* __Key constraints:__ Primary keys, foreign keys, and notable nullable fields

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
