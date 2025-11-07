# API Endpoint Reference

## Document Information

| Field | Value |
|-------|-------|
| **Version** | 1.1 |
| **Base URL** | `http://127.0.0.1:8000/` |
| **Authentication** | Django Session-based |
| **Date Format** | ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) |

---

## Table of Contents

1. [Public Endpoints](#public-endpoints)
2. [Authentication Endpoints](#authentication-endpoints)
3. [User-Specific Endpoints](#user-specific-endpoints)
4. [Booking Endpoints](#booking-endpoints)
5. [Admin Endpoints](#admin-endpoints)
6. [Error Responses](#error-responses)

---

## Public Endpoints

### 1. Root Redirect

**Endpoint:** `/`

**Method:** `GET`

**Authentication:** Not required

**Description:** Redirects to the flights list page.

**Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/`

---

### 2. List All Flights

**Endpoint:** `/flights/`

**Method:** `GET`

**Authentication:** Not required

**Description:** Displays a list of all available flights ordered by departure time. Supports filtering by origin, destination, and departure date.

**Query Parameters:**
- `origin` (integer, optional) - The ID of the origin airport.
- `destination` (integer, optional) - The ID of the destination airport.
- `departure_date` (string, optional) - The departure date in `YYYY-MM-DD` format.

**Response:**
- **Status Code:** `200 OK`
- **Content-Type:** `text/html`
- **Template:** `flights/index.html`

**Context Data:**
```python
{
    'flights': QuerySet[Flight],  # Filtered or all flights
    'form': FlightSearchForm,      # The search form instance
    'user': User                   # Current user object (or AnonymousUser)
}
```

---

### 3. Flight Detail

**Endpoint:** `/flights/<int:flight_id>/`

**Method:** `GET`

**Authentication:** Not required (booking requires auth)

**Description:** Displays detailed information about a specific flight, including a real-time seat selection map.

**URL Parameters:**
- `flight_id` (integer, required) - The ID of the flight

**Response:**
- **Status Code:** `200 OK` (if flight exists)
- **Status Code:** `404 Not Found` (if flight doesn't exist)
- **Content-Type:** `text/html`
- **Template:** `flights/flight_detail.html`

**Context Data:**
```python
{
    'flight': Flight,
    'passengers': QuerySet[Booking],
    'seat_map': list,
}
```

---

## Authentication Endpoints

### 4. User Registration

**Endpoint:** `/flights/register/`

**Method:** `GET`, `POST`

**Authentication:** Not required

**Description:** Allows new users to create an account.

**GET Request:**
- Returns registration form

**POST Request:**

**Form Data:**
```python
{
    'username': str,
    'first_name': str,
    'last_name': str,
    'email': str,
    'password1': str,
    'password2': str
}
```

**Success Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/`

---

### 5. User Login

**Endpoint:** `/flights/login/`

**Method:** `GET`, `POST`

**Authentication:** Not required

**Description:** Authenticates existing users.

**GET Request:**
- Returns login form

**POST Request:**

**Form Data:**
```python
{
    'username': str,
    'password': str
}
```

**Success Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/` or `next` parameter

---

### 6. User Logout

**Endpoint:** `/flights/logout/`

**Method:** `POST`

**Authentication:** Required

**Description:** Logs out the current user.

**Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/`

---

## User-Specific Endpoints

### 7. My Flights

**Endpoint:** `/flights/myflights/`

**Method:** `GET`

**Authentication:** Required (`@login_required`)

**Description:** Displays all bookings for the current user.

**Response:**
- **Status Code:** `200 OK`
- **Template:** `flights/my_flights.html`

**Context Data:**
```python
{
    'upcoming_flights': QuerySet[Booking],
    'past_flights': QuerySet[Booking]
}
```

---

### 8. My Profile

**Endpoint:** `/flights/profile/`

**Method:** `GET`, `POST`

**Authentication:** Required (`@login_required`)

**Description:** Allows users to view and update their profile information.

**GET Request:**
- Returns the profile form.

**POST Request:**

**Form Data:**
```python
{
    'first_name': str,
    'last_name': str,
    'seat_preference': str, # 'A', 'W', or 'M'
}
```

**Success Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/profile/`

---

### 9. Booking Dashboard

**Endpoint:** `/flights/dashboard/`

**Method:** `GET`

**Authentication:** Required (`@login_required`)

**Description:** Displays a dashboard with booking statistics.

**Response:**
- **Status Code:** `200 OK`
- **Template:** `flights/dashboard.html`

**Context Data:**
```python
{
    'popular_routes': QuerySet[Flight],
    'total_capacity': int,
    'total_bookings': int,
    'utilization': float,
    'chart_labels': str, # JSON string
    'chart_data': str,   # JSON string
}
```

---

## Booking Endpoints

### 10. Book Flight

**Endpoint:** `/flights/<int:flight_id>/book/`

**Method:** `POST`

**Authentication:** Required (`@login_required`)

**Description:** Books the current user on a specified flight with a selected seat.

**Form Data:**
```python
{
    'seat_number': str, # e.g., "12A"
    'csrfmiddlewaretoken': str
}
```

**Success Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/<flight_id>/`

---

### 11. Cancel Booking (Unbook)

**Endpoint:** `/flights/<int:flight_id>/unbook/`

**Method:** `POST`

**Authentication:** Required (`@login_required`)

**Description:** Cancels a user's booking on a specified flight.

**Success Response:**
- **Status Code:** `302 Found`
- **Redirect:** `/flights/<flight_id>/`

---

## Admin Endpoints

### 12. Django Admin Dashboard

**Endpoint:** `/admin/`

**Method:** `GET`

**Authentication:** Required (staff/superuser only)

**Description:** Django's built-in admin interface for managing all models.

---

## Error Responses

| Code | Meaning |
|------|---------|
| 200 | OK |
| 302 | Found (Redirect) |
| 400 | Bad Request |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Server Error |

---

## URL Routing Summary

```python
# airline/urls.py
urlpatterns = [
    path('admin/', admin.site.urls),
    path('flights/', include('flights.urls')),
    path('', RedirectView.as_view(url='/flights/')),
]

# flights/urls.py
urlpatterns = [
    path('', views.index, name='index'),
    path('<int:flight_id>/', views.flight_detail, name='flight_detail'),
    path('register/', views.register, name='register'),
    path('login/', views.login_view, name='login'),
    path('logout/', views.logout_view, name='logout'),
    path('myflights/', views.my_flights, name='my_flights'),
    path('<int:flight_id>/book/', views.book_flight, name='book_flight'),
    path('<int:flight_id>/unbook/', views.unbook_flight, name='unbook_flight'),
    path('dashboard/', views.dashboard, name='dashboard'),
    path('profile/', views.profile, name='profile'),
]
```
