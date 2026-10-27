<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>CST Guest House Wiki</span></h1><p><span>Welcome to the </span><strong><span>CST Guest House</span></strong><span> project wiki! This wiki documents the system workflow, booking process, and CI/CD pipeline used to build, test, and deploy the application.</span></p><h2><span>1. CI/CD Pipeline</span></h2><p><span>The CST Guest House project uses a Continuous Integration and Continuous Deployment (CI/CD) pipeline with GitHub Actions to automate building, testing, and deployment.</span></p><h3><span>Pipeline Workflow</span></h3><pre><code><span>Developer writes code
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
Are all tests passing?
        ├── No → Stop pipeline
        │
        └── Yes
              ↓
           Build Docker images
              ↓
           Deploy application</span></code></pre><h3><span>Pipeline Steps</span></h3><ol start="1"><li><p><strong><span>Code Development:</span></strong><span> Developers write and update the frontend and backend code.</span></p></li><li><p><strong><span>Git Commit:</span></strong><span> Developers commit their changes to the local Git repository.</span></p></li><li><p><strong><span>Push to GitHub:</span></strong><span> Changes are pushed to the remote repository.</span></p></li><li><p><strong><span>Automated Workflow:</span></strong><span> GitHub Actions triggers the CI/CD pipeline.</span></p></li><li><p><strong><span>Build Frontend:</span></strong><span> The frontend application is compiled and checked for build errors.</span></p></li><li><p><strong><span>Run Frontend Tests:</span></strong><span> Automated tests verify frontend functionality.</span></p></li><li><p><strong><span>Build Backend:</span></strong><span> The backend application is built and checked for errors.</span></p></li><li><p><strong><span>Run Backend Tests:</span></strong><span> Automated tests verify backend functionality.</span></p></li><li><p><strong><span>Test Validation:</span></strong><span> If any required build or test step fails, the pipeline stops. If all checks pass, the pipeline proceeds.</span></p></li><li><p><strong><span>Build Docker Images:</span></strong><span> Docker images are created for the application components.</span></p></li><li><p><strong><span>Deployment:</span></strong><span> The application is deployed to the configured environment.</span></p></li></ol><p><strong><span>Pipeline rule:</span></strong><span> Deployment should proceed only when all required build and test checks pass.</span></p><div><hr></div><h2><span>2. Guest House Booking Workflow</span></h2><p><span>The booking workflow describes how guests request accommodation and how administrators manage bookings, room assignments, check-in, and check-out.</span></p><h3><span>Booking Process Flowchart</span></h3><pre><code><span>flowchart TD
    A([Start]) --&gt; B[User opens the system]
    B --&gt; C[Register / Login]
    C --&gt; D[View available rooms]
    D --&gt; E[Select check-in and check-out dates]
    E --&gt; F{Is a room available?}

    F -- No --&gt; G[Show: No room available]
    G --&gt; E

    F -- Yes --&gt; H[Fill booking request]
    H --&gt; I[Enter name, contact details, purpose of visit, number of guests, and dates]
    I --&gt; J[Submit booking request]
    J --&gt; K[Booking status: PENDING]
    K --&gt; L[Admin receives booking request]
    L --&gt; M[Admin reviews request]
    M --&gt; N{Approve or reject?}

    N -- Reject --&gt; O[Booking status: REJECTED]
    O --&gt; P[User views rejection status]
    P --&gt; Q([End])

    N -- Approve --&gt; R[Admin assigns an available room]
    R --&gt; S[Booking status: APPROVED]
    S --&gt; T[User views booking confirmation]
    T --&gt; U[Guest arrives]
    U --&gt; V[Admin records CHECK-IN]
    V --&gt; W[Room status: OCCUPIED]
    W --&gt; X[Guest stays in guest house]
    X --&gt; Y[Admin records CHECK-OUT]
    Y --&gt; Z[Room status: AVAILABLE]
    Z --&gt; Q</span></code></pre><h3><span>Booking Process Steps</span></h3><ol start="1"><li><p><strong><span>Access the system:</span></strong><span> The user opens the CST Guest House website and registers or logs in.</span></p></li><li><p><strong><span>Browse rooms:</span></strong><span> The user views available rooms and selects check-in and check-out dates.</span></p></li><li><p><strong><span>Check availability:</span></strong><span> The system checks whether a suitable room is available for the selected dates.</span></p></li><li><p><strong><span>Submit booking request:</span></strong><span> If a room is available, the user submits the booking form with the following information:</span></p><ul><li><p><span>Full name</span></p></li><li><p><span>Contact details</span></p></li><li><p><span>Purpose of visit</span></p></li><li><p><span>Number of guests</span></p></li><li><p><span>Check-in date</span></p></li><li><p><span>Check-out date</span></p></li></ul></li><li><p><strong><span>Pending status:</span></strong><span> The system saves the request with the status </span><code><span>PENDING</span></code><span>.</span></p></li><li><p><strong><span>Admin review:</span></strong><span> The administrator reviews the booking request and decides whether to approve or reject it.</span></p></li><li><p><strong><span>Rejection:</span></strong><span> If rejected, the booking status changes to </span><code><span>REJECTED</span></code><span>, and the user can view the updated status.</span></p></li><li><p><strong><span>Approval and room assignment:</span></strong><span> If approved, the administrator assigns an available room and the booking status changes to </span><code><span>APPROVED</span></code><span>.</span></p></li><li><p><strong><span>Booking confirmation:</span></strong><span> The user can view the booking confirmation.</span></p></li><li><p><strong><span>Check-in:</span></strong><span> When the guest arrives, the administrator records check-in and the room status changes to </span><code><span>OCCUPIED</span></code><span>.</span></p></li><li><p><strong><span>Guest stay:</span></strong><span> The guest stays in the assigned room.</span></p></li><li><p><strong><span>Check-out:</span></strong><span> When the guest leaves, the administrator records check-out and the room status changes to </span><code><span>AVAILABLE</span></code><span>.</span></p></li></ol><div><hr></div><h2><span>3. Booking and Room Statuses</span></h2><p><span>The system maintains booking statuses separately from room statuses.</span></p><h3><span>Booking Status</span></h3>
Status | Description
-- | --
PENDING | The booking request has been submitted and awaits admin review.
APPROVED | The administrator has approved the booking and assigned a room.
REJECTED | The administrator has rejected the booking request.

<div><hr></div><h2><span>5. System Rules</span></h2><ul><li><p><span>Users must register or log in before submitting a booking request.</span></p></li><li><p><span>Check-out dates must be later than check-in dates.</span></p></li><li><p><span>The system must prevent conflicting room assignments for overlapping stays.</span></p></li><li><p><span>New booking requests must begin with the </span><code><span>PENDING</span></code><span> status.</span></p></li><li><p><span>Only authorized administrators can approve or reject bookings.</span></p></li><li><p><span>A room must be available for the requested dates before it can be assigned.</span></p></li><li><p><span>The room status changes to </span><code><span>OCCUPIED</span></code><span> at check-in and returns to </span><code><span>AVAILABLE</span></code><span> at check-out.</span></p></li><li><p><span>Deployment must occur only after all required frontend and backend builds and tests pass.</span></p></li></ul><div><hr></div><h2><span>6. Project Summary</span></h2><p><span>The CST Guest House system provides a structured way to manage room availability, guest booking requests, administrative approval, room assignments, and guest check-in and check-out. Its CI/CD pipeline automates application builds and tests to improve code quality and ensure that only validated changes proceed to deployment.</span></p><p><br></p></body></html><!--EndFragment-->
</body>
</html>