Welcome to the cst-guest-house wiki!

# Pipeline
Developer writes code
        ↓
Git Commit
        ↓
Push to GitHub
        ↓
GitHub Actions starts automatically
        ↓
Build frontend
        ↓
Run frontend tests
        ↓
Build backend
        ↓
Run backend tests
        ↓
If tests fail
        ↓
STOP

If tests pass
        ↓
Build Docker images
        ↓
Deployment

# Flow
Start
  ↓
User opens the system
  ↓
Register / Login
  ↓
View available rooms
  ↓
Select check-in and check-out dates
  ↓
System checks room availability
  ↓
Is a room available?
  ├── No → Show "No room available" → Select another date
  │
  └── Yes
        ↓
     Fill booking request
     - Name
     - Contact details
     - Purpose of visit
     - Number of guests
     - Check-in date
     - Check-out date
        ↓
     Submit booking request
        ↓
     Booking status = PENDING
        ↓
     Admin receives request
        ↓
     Admin reviews request
        ↓
     Approve or Reject?
        ├── Reject
        │     ↓
        │  Booking status = REJECTED
        │     ↓
        │  User views rejection status
        │
        └── Approve
              ↓
           Admin assigns available room
              ↓
           Booking status = APPROVED
              ↓
           User views booking confirmation
              ↓
           Guest arrives
              ↓
           Admin records CHECK-IN
              ↓
           Room status = OCCUPIED
              ↓
           Guest stays in guest house
              ↓
           Admin records CHECK-OUT
              ↓
           Room status = AVAILABLE
              ↓
             End