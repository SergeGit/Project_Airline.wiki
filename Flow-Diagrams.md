# Flight & Passenger Manager - User Flow Diagrams
Contains __5 detailed flowcharts__:
1. __Passenger Registration & Booking Flow__ - Complete journey from visitor to booked passenger
2. __View & Cancel Booking Flow__ - How users manage their existing bookings
3. __Admin Flight Management Flow__ - How admins create and manage airports, flights, passengers, and bookings
4. __Authentication Flow__ - Login, registration, and session management
5. __Booking Validation Flow__ - All the validation checks that happen when booking a flight

Each flow includes:
* Decision points (authentication checks, validation)
* Error handling paths
* Success scenarios
* Database operations

These diagrams will help you:
* Visualize the complete system before coding
* Identify potential edge cases
* Plan your validation logic
* Understand how components interact
* Reference during implementation

## 1. Passenger Registration & Booking Flow

```mermaid
flowchart TD
    Start([Visitor arrives at site]) --> ViewFlights[View flight list]
    ViewFlights --> ClickFlight[Click on flight detail]
    ClickFlight --> FlightDetail[View flight detail page]
    
    FlightDetail --> CheckAuth{Logged in?}
    CheckAuth -->|No| RegisterPrompt[See 'Login to book' message]
    CheckAuth -->|Yes| CheckSeats{Seats available?}
    
    RegisterPrompt --> ChooseAuth{Choose action}
    ChooseAuth -->|Register| RegPage[Go to registration page]
    ChooseAuth -->|Login| LoginPage[Go to login page]
    
    RegPage --> FillForm[Fill registration form]
    FillForm --> SubmitReg[Submit registration]
    SubmitReg --> ValidateReg{Valid?}
    ValidateReg -->|No| RegError[Show errors]
    RegError --> FillForm
    ValidateReg -->|Yes| AutoLogin[Auto-login user]
    
    LoginPage --> FillLogin[Enter credentials]
    FillLogin --> SubmitLogin[Submit login]
    SubmitLogin --> ValidateLogin{Valid?}
    ValidateLogin -->|No| LoginError[Show error]
    LoginError --> FillLogin
    ValidateLogin -->|Yes| LoggedIn[User logged in]
    
    AutoLogin --> RedirectFlights[Redirect to flights]
    LoggedIn --> RedirectFlights
    RedirectFlights --> ViewFlights
    
    CheckSeats -->|No| ShowFull[Show 'Flight full' message]
    CheckSeats -->|Yes| ShowSeatMap[Show seat map]
    ShowSeatMap --> SelectSeat[Select an available seat]
    SelectSeat --> ClickBook[Click 'Book Selected Seat']
    ClickBook --> CheckDupe{Already booked?}
    CheckDupe -->|Yes| DupeError[Show 'Already booked' error]
    CheckDupe -->|No| CreateBooking[Create booking record with selected seat]
    CreateBooking --> Success[Show success message]
    Success --> MyFlights[Redirect to 'My Flights']
    MyFlights --> End([Booking complete])
    
    ShowFull --> End
    DupeError --> FlightDetail
```

## 2. Passenger - View & Cancel Booking Flow

```mermaid
flowchart TD
    Start([User logged in]) --> NavMenu[Click 'My Flights' in nav]
    NavMenu --> MyFlightsPage[Load My Flights page]
    
    MyFlightsPage --> QueryBookings[Query user's bookings]
    QueryBookings --> HasBookings{Has bookings?}
    
    HasBookings -->|No| ShowEmpty[Show 'No bookings yet' message]
    ShowEmpty --> BrowseLink[Show link to browse flights]
    BrowseLink --> End([User can browse])
    
    HasBookings -->|Yes| DisplayList[Display booking list]
    DisplayList --> ShowDetails[Show flight details & seat]
    ShowDetails --> UserChoice{User action}
    
    UserChoice -->|View Details| ClickDetail[Click flight link]
    ClickDetail --> FlightDetailPage[Go to flight detail page]
    FlightDetailPage --> End2([View complete])
    
    UserChoice -->|Cancel| ClickCancel[Click 'Cancel Booking' button]
    ClickCancel --> ConfirmPrompt{Confirm cancellation in modal?}
    ConfirmPrompt -->|No| DisplayList
    ConfirmPrompt -->|Yes| DeleteBooking[Delete booking record]
    DeleteBooking --> FreeSeat[Free up seat]
    FreeSeat --> ShowSuccess[Show cancellation success]
    ShowSuccess --> RefreshList[Refresh booking list]
    RefreshList --> MyFlightsPage
```

## 3. Admin - Flight Management Flow

```mermaid
flowchart TD
    Start([Admin user]) --> Login[Login to Django admin]
    Login --> AdminDash[View admin dashboard]
    
    AdminDash --> ChooseTask{Choose task}
    
    ChooseTask -->|Manage Airports| AirportSection[Go to Airports section]
    AirportSection --> AirportAction{Action}
    AirportAction -->|Add| AddAirport[Click 'Add Airport']
    AddAirport --> FillAirport[Enter code, city, name]
    FillAirport --> SaveAirport[Save airport]
    SaveAirport --> ValidateAirport{Valid?}
    ValidateAirport -->|No| AirportError[Show validation errors]
    AirportError --> FillAirport
    ValidateAirport -->|Yes| AirportSuccess[Airport created]
    AirportSuccess --> AdminDash
    
    AirportAction -->|Edit| EditAirport[Select & edit airport]
    EditAirport --> UpdateAirport[Update fields]
    UpdateAirport --> SaveAirport
    
    AirportAction -->|Delete| DeleteAirport[Delete airport]
    DeleteAirport --> CheckUsage{In use by flights?}
    CheckUsage -->|Yes| CannotDelete[Show constraint error]
    CannotDelete --> AirportSection
    CheckUsage -->|No| ConfirmDelete[Confirm deletion]
    ConfirmDelete --> AirportDeleted[Airport deleted]
    AirportDeleted --> AdminDash
    
    ChooseTask -->|Manage Flights| FlightSection[Go to Flights section]
    FlightSection --> FlightAction{Action}
    FlightAction -->|Add| AddFlight[Click 'Add Flight']
    AddFlight --> FillFlight[Select origin & destination]
    FillFlight --> SetTimes[Set departure & arrival times]
    SetTimes --> SetCapacity[Set seat capacity]
    SetCapacity --> SaveFlight[Save flight]
    SaveFlight --> ValidateFlight{Valid?}
    ValidateFlight -->|No| FlightError[Show errors: origin=destination, times, etc]
    FlightError --> FillFlight
    ValidateFlight -->|Yes| FlightSuccess[Flight created]
    FlightSuccess --> AdminDash
    
    FlightAction -->|View Bookings| SelectFlight[Select flight]
    SelectFlight --> ViewBookings[View passenger list]
    ViewBookings --> BookingDetails[See booking details]
    BookingDetails --> BookingAction{Action}
    BookingAction -->|Add Passenger| AddToFlight[Click 'Add booking']
    AddToFlight --> SelectPassenger[Select passenger]
    SelectPassenger --> AssignSeat[Assign seat]
    AssignSeat --> SaveBooking[Save booking]
    SaveBooking --> ValidateBooking{Valid?}
    ValidateBooking -->|No| BookingError[Show error: duplicate, capacity]
    BookingError --> ViewBookings
    ValidateBooking -->|Yes| BookingSuccess[Booking created]
    BookingSuccess --> ViewBookings
    
    BookingAction -->|Remove Passenger| RemoveBooking[Delete booking]
    RemoveBooking --> BookingDeleted[Booking removed]
    BookingDeleted --> ViewBookings
    
    BookingAction -->|Done| AdminDash
    
    ChooseTask -->|Manage Passengers| PassengerSection[Go to Passengers section]
    PassengerSection --> PassengerAction{Action}
    PassengerAction -->|Add| AddPassenger[Click 'Add Passenger']
    AddPassenger --> FillPassenger[Enter name & email]
    FillPassenger --> LinkUser{Link to user?}
    LinkUser -->|Yes| SelectUser[Select user account]
    LinkUser -->|No| SkipUser[Leave user field empty]
    SelectUser --> SavePassenger[Save passenger]
    SkipUser --> SavePassenger
    SavePassenger --> ValidatePassenger{Valid?}
    ValidatePassenger -->|No| PassengerError[Show validation errors]
    PassengerError --> FillPassenger
    ValidatePassenger -->|Yes| PassengerSuccess[Passenger created]
    PassengerSuccess --> AdminDash
    
    PassengerAction -->|Edit/Delete| ManagePassenger[Edit or delete passenger]
    ManagePassenger --> AdminDash
    
    ChooseTask -->|Logout| End([Session ends])
```

## 4. Authentication Flow

```mermaid
flowchart TD
    Start([User on any page]) --> CheckAuth{Authenticated?}
    
    CheckAuth -->|Yes| ShowNav[Show: My Flights, Dashboard, Profile, Logout]
    ShowNav --> UserActions[Browse & book flights]
    
    CheckAuth -->|No| ShowPublicNav[Show: Login, Register]
    ShowPublicNav --> PublicActions[Browse flights only]
    
    PublicActions --> TryBook[Attempt to book]
    TryBook --> RedirectLogin[Redirect to login with 'next' param]
    RedirectLogin --> LoginForm[Show login form]
    
    ShowPublicNav --> ChooseReg[Click Register]
    ChooseReg --> RegForm[Show registration form]
    RegForm --> FillReg[Fill form: username, email, password]
    FillReg --> SubmitReg[Submit registration]
    SubmitReg --> ValidateReg{Validation}
    ValidateReg -->|Username exists| RegError1[Show 'Username taken']
    ValidateReg -->|Weak password| RegError2[Show password requirements]
    ValidateReg -->|Email invalid| RegError3[Show 'Invalid email']
    RegError1 --> RegForm
    RegError2 --> RegForm
    RegError3 --> RegForm
    ValidateReg -->|Success| CreateUser[Create User & Passenger]
    CreateUser --> AutoLogin[Auto-login user]
    AutoLogin --> CreateSession[Create session]
    CreateSession --> RedirectNext[Redirect to 'next' or flights]
    
    LoginForm --> FillLogin[Enter username & password]
    FillLogin --> SubmitLogin[Submit login]
    SubmitLogin --> ValidateLogin{Credentials valid?}
    ValidateLogin -->|No| LoginError[Show 'Invalid credentials']
    LoginError --> LoginForm
    ValidateLogin -->|Yes| AuthUser[Authenticate user]
    AuthUser --> CreateSession
    
    RedirectNext --> LoggedInState[User authenticated]
    LoggedInState --> FullAccess[Access to all features]
    
    FullAccess --> Logout[Click Logout]
    Logout --> DestroySession[Destroy session]
    DestroySession --> ShowPublicNav
```

## 5. Booking Validation Flow

```mermaid
flowchart TD
    Start([User clicks 'Book Selected Seat']) --> CheckLogin{User logged in?}
    CheckLogin -->|No| RedirectLogin[Redirect to login]
    RedirectLogin --> End1([Booking blocked])
    
    CheckLogin -->|Yes| GetFlight[Retrieve flight from DB]
    GetFlight --> FlightExists{Flight exists?}
    FlightExists -->|No| Error404[Show 404 error]
    Error404 --> End2([Booking blocked])
    
    FlightExists -->|Yes| GetPassenger[Get/create passenger for user]
    GetPassenger --> CheckDupe{Booking exists?}
    CheckDupe -->|Yes| ErrorDupe[Show 'Already booked' error]
    ErrorDupe --> End3([Booking blocked])
    
    CheckDupe -->|No| CheckSeatSelected{Seat selected?}
    CheckSeatSelected -->|No| ErrorNoSeat[Show 'You must select a seat' error]
    ErrorNoSeat --> End4([Booking blocked])

    CheckSeatSelected -->|Yes| CheckSeatAvailable{Seat still available?}
    CheckSeatAvailable -->|No| ErrorSeatTaken[Show 'Seat is already booked' error]
    ErrorSeatTaken --> End5([Booking blocked])

    CheckSeatAvailable -->|Yes| CreateBooking[Create Booking record with selected seat]
    CreateBooking --> SaveToDB[Save to database]
    SaveToDB --> DBSuccess{Save successful?}
    
    DBSuccess -->|No| ErrorDB[Show database error]
    ErrorDB --> End6([Booking blocked])
    
    DBSuccess -->|Yes| SuccessMsg[Show success message]
    SuccessMsg --> UpdateUI[Update flight detail view]
    UpdateUI --> End7([Booking complete])
```

## Navigation Hierarchy

```
Root (/)
├── /flights/ (Public)
│   └── /flights/<id>/ (Public, booking requires auth)
├── /register/ (Public)
├── /login/ (Public)
├── /myflights/ (Requires auth)
├── /dashboard/ (Requires auth)
├── /profile/ (Requires auth)
├── /flights/<id>/book/ (POST only, requires auth)
├── /flights/<id>/unbook/ (POST only, requires auth)
└── /admin/ (Requires staff/superuser)
    ├── Airports
    ├── Flights
    ├── Passengers
    └── Bookings
```
