Q1. Role of Frontend (FE)
Explain the role of Frontend (FE) in a web application?
A.The front-end is the part of a web aplication that users directly see and interact with . It focuses on creating a smooth,visually appealing, and user-friendly experience.
![Web-application-Architecture](![alt text](web-application-architecture-overview-diagram.jpg))
=>User Interface(UI):
        The front-end is responsible for designing and displaying the layout of the application. This includes buttons, forms, text, images, navigation bars, and overall page structure. A good UI helps users understand how to use the application easily.
=>User Interaction:
        Frontend handles all user actions such as clicking buttons, filling forms, scrolling pages, and submitting data. It provides instant feedback like form validation messages, loading indicators, and error alerts, improving usability.
=>Communication with Backend:
        The frontend sends user data to the backend using APIs(usually via HTTP requests like GET and POST)and recieves responses such as JSON data. Based on this data, the frontend updates the UI dynamically without reloading the page.
        ![Front-End_Role](![alt text](Frontend.png))
Example:
    When a user logs in, the frontend collects the email and password, sends it to the backend, and displays success or error messages based on the response.

Q2. Role of Backend (BE)
Explain the role of Backend (BE) in a web application?
A.The backend is the behind the scenes part of a web application. It manages logic, data, and security.
=>Server-side processing:
     The backend processes client requests, applies rules, and generates responses. It handles tasks such as calculations, validations and workflows that should not be exposed to users.
=>Database Handling:
     The backend  interacts with databases to stor, retrieve, update and delete data. This includes user accounts, product details, orders, and application records.
=>Security and Authentication:
     The backend ensures data security by managing authentication and authorization . It verifies user credentials, controls access to resources, encrypts sensitive data, and protects against threats like SQL injection.
![Back-End-Role](Backend.png)
Example:
     when a user places an order, the backend verifies the user,  checks stock availability, saves the order in the database, and confirms the purchase.

Q3. Business Logic
What is Business Logic? Explain in detail and give at least 3 real-world examples where business logic is applied in a web application?
A.Business logic refers to the set of rules and decision-making processes that define how a business operates within a web application. It determines what should happen when certain actions occur.
![Business-Logic](![alt text](<Business logic.png>))
=>Key Points:
      *It acts as a bridge between user actions and data dtorage.
      *It ensures consistency and correctness of application behavior.
      *It enforces company policies and rules.
Real-World Examples:
    =>E-Commerce Discount System:
        If the cart value exceeds Rs.5000, apply a 10% disount. This rule is part of business logic.
    =>Banking Application:
         A user cannot withdraw more money than their account balance. This validation is business logic.
    =>Online Exam Pattern:
         Once the exam time expires, answers cannot be submitted. Time based restrictions are handled by business logic.

Q4. Client–Server Model
What is the Client–Server Model? Explain:
A.The client-server model is a communication structure where clients request services and servers provide them.
=>Client:
       The client is usually a web browser or mobile app used by the user. It sends requests and displays responses.
=>Server:
    The server processes  client requests,applies business logic, accesses databases, and returns responses.
 *Communication process:
    ->Client sends a request(HTTP/HTTPS).
    ->Server processes the request.
    ->Server sends a response(data or status).
    ->Client displays the result to the user.
    ![Client-server model](![alt text](<client server model.png>))   

Q5. Three-Tier Architecture
What is 3-Tier Architecture in web applications? Explain each layer:
A.Three-tier architecture divides a web application into separate layers to improve scalability, security, and maintainability.
=>Presentation Layer:
    This is the frontend layer. It handles UI and user interactions.
=>Application/Business Layer:
    This layer contains business logic. It processes data, applies rules, and manages workflows.
=>Data Layer:
    This layer manages databases and data Storage.
=> why this architecture is used:
    *Easier maintenance
    *Better scalability
    *Improved security
    *Clear separation of responsibilities.
    ![Three-tier Architecture](![alt text](Three-tier.jpg))

Q6. JavaScript as a Backend Language
Why is JavaScript used as a backend language? 
A.JavaScript is widely used as a backend language because of its speed, flexibility, and large ecosystem.
=>Performance:
      JavaScript uses non-blocking, event-driven architecture, making it efficient for handling multiple requests.
=>Ecosystem:
     JavaScript has a vast ecosystem wit thousands of libraries and tools available through npm, speeding up development.
=>Popular backend frameworks:
     Node.js allows JavaScript to run on servers, enabling developers to use the same language for both front-end and back-end.
     =>Benifits:
     *Faster development
     *Code reusability
     *Large community support