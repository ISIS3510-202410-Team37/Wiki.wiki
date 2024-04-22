# Implemented Business Questions
## Corrected Business Questions
We didn´t receive any feedback regarding the business questions, so, we keep working using the ones created in the first Sprint.

## Selected Business Questions for implementation
### Type 1
- What features are causing the application to crash? WHY: By analyzing specific features and identifying where our app is having difficulties, we could enhance the product we are developing.
- What are the main devices the app is being used in? Are they newer versions or older ones? WHY: This question allows us to understand the main devices and versions our app is being used in, in that way, we could attend the problem of fragmentation and make a better experience to users solving bugs and having version control.
- What is the current memory usage pattern of the app across different devices, and how does it vary based on user interactions and engagement levels? WHY: We can observe the behavior of our app and if it's performance is in a good level for user experience so we don't consume a lot of memory and it can be a fast and good application. (Mariana Díaz)

### Type 2
- How far (in kilometers) is the user from the campus area? WHY: Is important for the user to know how far he is from the campus so he can know why some features of the application are relevant depending in his location.
- What are the most visited restaurants of the ones suggested by the app that users visit? WHY: Users could see in their screen the most visited restaurants by students
-What are the user´s favorite dishes of the restaurants visited? WHY: User could see in the screen the plates he/she likes the most depending on the quantity bought. (David Rincón)

# Analytics Pipeline
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/875c06bf-3a35-4f2f-ba1b-ff578e5764ea)

What we aim to achieve with this pipeline is to gather data from mobile devices. Firebase Firestore will handle this data collection, following which we'll undergo some processes to analyze the information and create dashboards, implement necessary notifications, and potentially provide a data science service. Our plan is to accomplish this using services offered by Google Analytics and Crashlytics.

# Architectural Design
## Diagrams and Rationale
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/34bd7b30-a291-4612-aa21-77cca6df34a9)


In the initial architecture diagram, we outline the foundational structure of our application, recognizing that it's subject to evolution through forthcoming sprints, as per the ethos of design thinking. Envisioning a central server unit with at least two pairs of in-sequence servers, we anticipate a manageable volume of requests, necessitating two internal servers: one serving as the primary server and the other as an active fallback in case of failure. Load balancing mechanisms ensure equitable distribution of tasks, with a failover system transferring all load to the operational server until the fault is rectified. Each internal server comprises two distinct components: one managing HTTP request input/output and the other handling business logic and CRUD operations, adaptable to future architecture and framework decisions. The web server orchestrates HTTP traffic, coordinating with application servers to fulfill requests, while these servers, in turn, interface with a repository to interact with the database for CRUD operations, ensuring uninterrupted application functionality. Additionally, an analytics server, implementing a pipe and filter model, dynamically computes analytics-driven insights, connected to the main server via an external service adapter.

## Candidate Deployments
### Firebase Deployment
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/dd292ea6-3f5e-4730-b202-3f916816ce08)

### Flask Deployment
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/d4d9970f-4454-4b2a-a633-7f402aef3610)

### Architecture Styles used in the deployments


Implementing architectural styles such as Client-Server for the Flask server, REST for Firebase server/database requests, and Pipe & Filter for the analytics pipeline brings significant benefits to the overall deployment framework:

- **Client-Server:** By adhering to the Client-Server architecture for the Flask server, we ensure a clear separation of concerns between client-side interfaces and server-side logic. This separation enhances modularity, facilitating easier updates and replacements of individual components without disrupting the entire system.

- **REST:** Embracing REST architecture for requests with the Firebase server/database establishes a standardized approach to interactions between systems, fostering interoperability and smooth integration. RESTful APIs offer a uniform interface for accessing and manipulating resources, simplifying communication between different software components.

- **Pipe & Filter:** Leveraging Pipe & Filter architecture for the analytics pipeline allows us to create modular, reusable components for data processing. This architectural style promotes flexibility by enabling the construction of pipelines composed of independent processing steps, each performing specific tasks or transformations on the data. Breaking down the analytics process into discrete filters connected via pipes results in a highly adaptable and scalable pipeline. 

## Architecture and Design Patterns used

- **Builder**: The builder pattern is utilized in this application to construct custom app bars (CustomAppBar) dynamically with varying configurations across different views. The CustomAppBarBuilder class encapsulates the logic for creating these app bars by allowing the setting of parameters such as the right widget, screen height, screen width, and whether to show a back button. This builder pattern promotes code reusability and flexibility by separating the construction of CustomAppBar instances from their representation. In the application views the CustomAppBarBuilder is used to create a custom app bar with a specific parameter called rightwidget that can include any widget of any type. This ensures a consistent and organized way to manage app bar configurations throughout the application. Furthermore, the builder pattern is also used for the construction of CustomSettingOptionWithIcons widgets, allowing for flexible and clear setting of properties like items, user ID, and editing states through method chaining. This approach significantly improves code readability and maintainability by abstracting the complex setup process. It's particularly beneficial as it enables conditional configurations and optional parameters without cluttering the code with lengthy constructors or nullable parameters. Additionally, this pattern promotes reusability; the same builder structure can be effortlessly adapted to construct different instances of the widget with varying configurations, enhancing the development efficiency across our application by providing a standardized way to create complex widgets tailored to specific needs.
- **Repository**: In our project, we opted for the Repository pattern to address the need for a unified and flexible data access layer. The Repository serves as an intermediary between the application's business logic and various data sources, such as databases or external APIs. It abstracts away the complexities of data storage and retrieval by providing a clean and consistent interface for accessing data entities. This abstraction allows us to decouple the business logic from the specifics of data storage, promoting modularity and easing maintenance. 
- **Singleton**: The implementation of the Singleton pattern in the firebase_service.dart file establishes a singular instance of the Firebase database, providing centralized access to these critical resources throughout the Flutter application. This approach not only optimizes resource usage by avoiding redundant instantiation but also ensures data consistency and facilitates maintenance through a unified point of access. Singleton design promotes scalability and simplifies code management by encapsulating the creation and management of instances, thereby enhancing the application's efficiency and maintainability.
- **MVVM**: We use the MVVM architecture for this app because it facilitates code maintenance and improves readability. Additionally, MVVM enables reactive communication between the view and the ViewModel, ensuring dynamic updates in the user interface in response to data changes. Also, MVVM gives the chance to mantain scalability, this gives the posibility to modify and extend UI elements without affecting the business logic. In last place, MVVM promotes reusability of code components, as ViewModels can be reused across multiple UI elements with different Views. This reduces redundancy and improves code consistency throughout the application.

## Kotlin Architecture View
![Kotlin Architecture View](https://github.com/ISIS3510-202401-Team31/Wiki/assets/69691593/d4216d95-8669-4111-811a-72dcdcdb0810)

## Flutter Architecture View
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/7531c213-570d-4a31-972d-067fecb7336a)

In the previous architecture, we can observe the structure of the Flutter application, which follows the Model-View-ViewModel (MVVM) pattern, a well-established pattern that separates responsibilities within the application. With this pattern, we can isolate the model and data access layers from how users perceive the data, employing a mediator that manages interactions between them. This segregation helps to minimize coupling between different components of the application. 

# Implemented Features
**1. Functionalities using phone´s sensors:** The restaurants shown have the distance between them and the user. The user is able to take a picture for his profile.

**2. Functionalities answering type 2 questions:** Show the distance between the campus and the user in his profile.

**3. Context Aware Functionality:** Filter just for nearby restaurants according to user´s location.

**4. Smart Feature:** Show recommended restaurants for the user based on his preferences.

**5. User Authentication functionality:** Authentication using email and password. (Sign up request name, email, password and password confirmation)

**6. Functionalities using external services:** Show the restaurant´s detail with all the information provided by the backend.

# Ethics Video

https://uniandes-my.sharepoint.com/:v:/g/personal/m_diaza2_uniandes_edu_co/EZbVLH39EhtMrKUgYP3j2v0B162Ecf-cpxJM5ILqeoL0ng

# Application Release

## Flutter

https://github.com/ISIS3510-202401-Team31/Flutter/releases/tag/v1.0.0

**!!!!The endpoint for the smart feature API is running in an AWS server that is shut down for the moment due to financial reasons, if tested is needed please contact m.diaza2@uniandes.edu.co**

## Kotlin

https://github.com/ISIS3510-202401-Team31/Android-Kotlin/releases/tag/V0.1

# Tools Evidence

## Flutter Project

https://github.com/orgs/ISIS3510-202401-Team31/projects/2

https://github.com/ISIS3510-202401-Team31/Flutter/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Flutter/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Flutter/milestones

## Backend Project

https://github.com/orgs/ISIS3510-202401-Team31/projects/4

https://github.com/ISIS3510-202401-Team31/Backend/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Backend/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Backend/milestones

## Analytics Project

https://github.com/orgs/ISIS3510-202401-Team31/projects/5

https://github.com/ISIS3510-202401-Team31/Analytics/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Analytics/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202401-Team31/Analytics/milestones