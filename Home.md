<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>CST Guest House Wiki</span></h1><p><span>Welcome to the </span><strong><span>CST Guest House</span></strong><span> project wiki! This wiki explains the system workflow and CI/CD pipeline used to build, test, and deploy the application.</span></p><h2><span>1. CI/CD Pipeline</span></h2><p><span>The CI/CD pipeline automates the process of building, testing, and deploying the application using GitHub Actions.</span></p><h3><span>Pipeline Flow</span></h3><pre><code><span>Developer writes code
        |
        v
Git Commit
        |
        v
Push to GitHub
        |
        v
GitHub Actions starts automatically
        |
        v
Build frontend
        |
        v
Run frontend tests
        |
        v
Build backend
        |
        v
Run backend tests
        |
        v
Are all tests passing?
        |
   +----+----+
   |         |
   No       Yes
   |         |
   v         v
 STOP    Build Docker images
             |
             v
          Deployment</span></code></pre><h3><span>Pipeline Description</span></h3><ol start="1"><li><p><span>Developers write and update the application code.</span></p></li><li><p><span>Changes are committed to the local Git repository.</span></p></li><li><p><span>Developers push their changes to GitHub.</span></p></li><li><p><span>GitHub Actions automatically starts the configured workflow.</span></p></li><li><p><span>The frontend is built and tested.</span></p></li><li><p><span>The backend is built and tested.</span></p></li><li><p><span>If a required build or test fails, the pipeline stops.</span></p></li><li><p><span>If all required checks pass, Docker images are built.</span></p></li><li><p><span>The application is deployed to the configured environment.</span></p></li></ol><h2><span>2. Guest House Booking Workflow</span></h2><p><span>The booking workflow describes how guests book rooms and how administrators manage reservations.</span></p><h3><span>Booking Flowchart</span></h3><pre><code><span>flowchart TD
    A([Start]) --&gt; B[User opens the system]
    B --&gt; C[Register / Login]
    C --&gt; D[View available rooms]
    D --&gt; E[Select check-in and check-out dates]
    E --&gt; F{Is a room available?}

    F -- No --&gt; G[Show No room available]
    G --&gt; E

    F -- Yes --&gt; H[Fill booking request]
    H --&gt; I[Enter guest details]
    I --&gt; J[Submit booking request]
    J --&gt; K[Booking status: PENDING]
    K --&gt; L[Admin receives request]
    L --&gt; M[Admin reviews request]
    M --&gt; N{Approve or Reject?}

    N -- Reject --&gt; O[Booking status: REJECTED]
    O --&gt; P[User views rejection status]
    P --&gt; Z([End])

    N -- Approve --&gt; Q[Admin assigns available room]
    Q --&gt; R[Booking status: APPROVED]
    R --&gt; S[User views booking confirmation]
    S --&gt; T[Guest arrives]
    T --&gt; U[Admin records CHECK-IN]
    U --&gt; V[Room status: OCCUPIED]
    V --&gt; W[Guest stays in guest house]
    W --&gt; X[Admin records CHECK-OUT]
    X --&gt; Y[Room status: AVAILABLE]
    Y --&gt; Z</span></code></pre><h3><span>Booking Request Details</span></h3><p><span>The guest must provide:</span></p><ul><li><p><span>Full name</span></p></li><li><p><span>Contact details</span></p></li><li><p><span>Purpose of visit</span></p></li><li><p><span>Number of guests</span></p></li><li><p><span>Check-in date</span></p></li><li><p><span>Check-out date</span></p></li></ul><h3><span>Booking Process</span></h3><ol start="1"><li><p><span>The user registers or logs in.</span></p></li><li><p><span>The user views available rooms and selects the desired dates.</span></p></li><li><p><span>The system checks room availability for those dates.</span></p></li><li><p><span>If no room is available, the user selects different dates.</span></p></li><li><p><span>If a room is available, the user submits a booking request.</span></p></li><li><p><span>The booking status becomes </span><code><span>PENDING</span></code><span>.</span></p></li><li><p><span>The administrator reviews the request.</span></p></li><li><p><span>The administrator either rejects the request or approves it and assigns a room.</span></p></li><li><p><span>The user views the booking status or confirmation.</span></p></li><li><p><span>At arrival, the administrator records check-in and changes the room status to </span><code><span>OCCUPIED</span></code><span>.</span></p></li><li><p><span>At departure, the administrator records check-out and changes the room status to </span><code><span>AVAILABLE</span></code><span>.</span></p></li></ol><h2><span>3. Booking Status</span></h2>
Status | Description
-- | --
PENDING | The request is awaiting administrator review.
APPROVED | The booking has been approved and a room assigned.
REJECTED | The booking request has been rejected.

<h2><span>6. System Rules</span></h2><ul><li><p><span>Users must log in before submitting booking requests.</span></p></li><li><p><span>Check-out must be later than check-in.</span></p></li><li><p><span>The system must prevent overlapping room assignments.</span></p></li><li><p><span>New booking requests must start with </span><code><span>PENDING</span></code><span>.</span></p></li><li><p><span>Only authorized administrators can approve or reject bookings.</span></p></li><li><p><span>Rooms must be available for the requested dates before assignment.</span></p></li><li><p><span>Deployment proceeds only when all required builds and tests pass.</span></p></li></ul><h2><span>7. Project Summary</span></h2><p><span>The CST Guest House system simplifies room booking, reservation approval, room allocation, and guest check-in and check-out. The CI/CD pipeline uses GitHub Actions to automate builds and tests before deployment.</span></p></body></html><!--EndFragment-->
</body>
</html>