<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>CST Guest House — Product Backlog</span></h1><h2><span>1. Overview</span></h2><p><span>The CST Guest House system is a web-based application that allows users to register, log in, view available rooms, and submit booking requests. Administrators can manage booking requests, approve or reject reservations, assign rooms, and record guest check-in and check-out.</span></p><p><span>The project also uses a CI/CD pipeline with GitHub Actions to build and test the frontend and backend, build Docker images, and deploy the application when the required checks pass.</span></p><h2><span>2. Product Backlog</span></h2><p><span>The following table lists the main features and requirements of the CST Guest House system in order of priority.</span></p>
ID | User Story | Priority | Story Points
-- | -- | -- | --
US01 | As a user, I want to register an account so that I can access the guest house system. | High | 5
US02 | As a registered user, I want to log in and log out securely so that I can access my account. | High | 3
US03 | As a user, I want to view available rooms so that I can choose suitable accommodation. | High | 3
US04 | As a user, I want to select check-in and check-out dates so that I can check room availability for my intended stay. | High | 5
US05 | As a user, I want the system to check room availability so that I do not request an unavailable room. | High | 8
US06 | As a user, I want to submit a booking request with my personal details so that the administrator can review it. | High | 5
US07 | As a user, I want to view my booking status so that I know whether my request is pending, approved, or rejected. | High | 5
US08 | As an administrator, I want to view booking requests so that I can manage guest reservations. | High | 5
US09 | As an administrator, I want to approve or reject booking requests so that I can control guest house reservations. | High | 5
US10 | As an administrator, I want to assign an available room to an approved booking so that guests receive their room allocation. | High | 5
US11 | As a user, I want to view my booking confirmation so that I can confirm the details of my reservation. | High | 3
US12 | As an administrator, I want to record guest check-in so that the system tracks occupied rooms. | High | 5
US13 | As an administrator, I want to record guest check-out so that the room becomes available for future bookings. | High | 5
US14 | As an administrator, I want to manage room details and room status so that room information remains accurate. | High | 5
US15 | As an administrator, I want to view guest and booking information so that I can manage guest house operations. | Medium | 3
US16 | As a developer, I want frontend and backend tests to run automatically so that code quality can be checked before deployment. | High | 5
US17 | As a developer, I want the frontend and backend to build automatically so that build errors are detected early. | High | 3
US18 | As a developer, I want Docker images to be built after successful tests so that the application can be packaged consistently. | High | 5
US19 | As a developer, I want the application to be deployed after successful builds and tests so that users can access the latest working version. | High | 5

<h2><span>6. Definition of Done</span></h2><p><span>A backlog item is considered complete when:</span></p><ul><li><span><input></span><div><p><span>The feature meets its acceptance criteria.</span></p></div></li><li><span><input></span><div><p><span>The implementation follows the project requirements.</span></p></div></li><li><span><input></span><div><p><span>Relevant frontend and backend tests pass.</span></p></div></li><li><span><input></span><div><p><span>Input validation and error handling are implemented.</span></p></div></li><li><span><input></span><div><p><span>Authentication and authorization are tested where applicable.</span></p></div></li><li><span><input></span><div><p><span>The code is committed and pushed to GitHub.</span></p></div></li><li><span><input></span><div><p><span>Required CI/CD checks pass.</span></p></div></li><li><span><input></span><div><p><span>Documentation is updated where necessary.</span></p></div></li></ul><h2><span>7. Expected Outcome</span></h2><p><span>The completed CST Guest House system will provide a structured process for room availability checking, booking submission, administrative approval, room assignment, and guest check-in and check-out. The CI/CD pipeline will help ensure that application changes are built and tested before Docker image creation and deployment.</span></p><p><br></p></body></html><!--EndFragment-->
</body>
</html>