## Architecture
![image](https://github.com/user-attachments/assets/cb4bf08f-9676-42c7-a7d1-170483eba6bd)
Our architecture entails a front-end application, a RESTful back-end application, and a MySQL database. The front-end is built using Vue.js, and the back-end is built using Java, Spring Boot and Maven. Our database is hosted on Google Cloud.


**Front-end**

The front-end application is built using the javascript framework Vue.js. We chose Vue because of its component based system and ease of use, which allowed for efficient development. The project is configured with vite to ensure a fast build process.


**Back-end**

Our back-end application is built using Java. We use Maven, a build automation tool for java projects, to manage the project's dependencies, and we use Spring Boot to implement our RESTful API.


**Database**

We use a MySQL database to store and manage our system's data. To streamline development and ensure reliability, our database is hosted on Google Cloud, which includes tools for managing the database, including backups and security features.

## Project structure
In our front-end, we are using several libraries including pinia for state management, vue-router for navigation between pages and axios for http requests to the back-end api's. In our back-end, we are using spring-boot-starter-web for REST controllers, spring-boot-starter-security for handling authentication, and spring-boot-starter-mail for sending emails from our krisefikser.team gmail. 

### Back-end
![image](https://github.com/user-attachments/assets/5a272109-eb3e-436a-ad90-ac9e378db6ba)
![image](https://github.com/user-attachments/assets/f1ff852e-8b90-4202-8220-d8b03f1c7d06)

**.github**

The directory containing the pipeline for the back-end

**src**

This directory contains the code for running the application. It is further divided for better organization:
* api
  * controller
  * dto
* config
* persistance
  * entity
  * enums
  * repository
* security
* service

**test**

This directory contains the application's unit and integration tests. 

**pom.xml**

This file contains the external dependencies used by the back-end.

### Front-end
![image](https://github.com/user-attachments/assets/4d21fe40-e2a2-4a81-bd2b-a1ac6d0f802c)
![image](https://github.com/user-attachments/assets/efdd8486-2cce-4581-ad5f-db88825d692f)

**.github**

The directory containing the pipeline for our frontend

**cypress**

The directory containing the end-to-end cypress tests

**src**

The directory containing the application code. It is also divided for better organization:

* assets
* components
* lib
* router
* service
* stores
* types
* views
* App.vue
* main.js

**tests/unit**

The directory containing the unit tests

## Class diagram
![image](https://github.com/user-attachments/assets/93b2949d-112e-4c3e-b50a-f8ca03fc5b43)
This class diagram was created with Intellij. It shows all of our classes and its methods in the back-end. 


## Server-services (Server-tjenester)
**AdminController**

The admin controller handles admin related requests. This includes endpoints for inviting new admins, setting up new admins, resetting passwords for admins, fetching all admins and deleting an admin.

**AuthController**

The auth controller handles authentication related requests. This includes endpoints for registering a user, logging in, confirming a user's email, and resetting a user's password

**HouseholdController**

The household controller handles household related requests. This includes endpoints for creating and managing the household, adding and removing registered and unregistered members, changing the owner of the household and getting the positions of household members so a member can see where their fellow members are on the map. 

**IncidentController**

The incident controller handles incident related requests. This includes endpoints for creating, updating and deleting incidents, which are all protected and only available for admins. It also includes an endpoint for for getting all incidents so users can see incidents on the map. 

**ScenarioController**

The scenario controller handles scenario related requests. This includes endpoints for creating and updating scenarios, which are protected and only available for admins. It also includes endpoints for getting all scenarios and getting a scenario by id, so users can read about the scenarios. 

**ItemController**

The item controller handles item related requests. This includes endpoints for getting all items, getting items by id, getting items by type and getting paginated items. This is useful because we have almost 800 items the user can choose to add to their storage.

**MapIconController**

The map icon controller handles MapIcon related requests. This includes endpoints for creating, updating and deleting map icons, which are protected and only available for admins. It also includes endpoints for getting map icons so users can see them on the map, and for finding the closest map icon by type, so a user can, for example, find their closest food station.

**MembershipRequestController**

The membership request controller handles membership request related requests. This includes sending invitations and join requests, getting invitations and join requests, accepting, declining and canceling requests.

**NewsController**

The news controller handles news related requests. This includes an endpoint for getting the news, which is available for all users, and endpoints for creating, editing and deleting news, which are protected and only available to admins. 

**NotificationController**

The notification controller handles notification related requests. This includes endpoints for getting notifications and marking a notification as read.

**StorageController**

The storage controller handles storage related requests. This includes endpoints for getting storageItems for a given household, optionally filtered by type, getting items that are expiring before a given date, adding, updating and removing storageItems from the user's household.

**UserController**

The user controller handles user related requests. This includes getting details about the current user, getting details about the current user's household, a check to see if an a user with a given email exists in the system, and getting the storageItems for the current user's household.

**WebSocketController**

The WebSocket controller handles web socket related requests. This includes one endpoint for updating the current user's position, and alerting their household members to the update. For notifications, the application creates notifications for relevant actions, defined in other controllers, and notifies client channels with a Simp messaging template, but there is no endpoint for this in the WebSocketController. The client channels' prefixes are defined in the programs WebsocketConfig file.  


## Database model
<img width="2066" alt="ER-Diagram_Sys2_1" src="https://github.com/user-attachments/assets/6e4e7c04-6cb7-4f0c-9b46-9c72428d4dbd" />



The above image shows the ER-diagram for our database. It shows our eleven tables, and the relationships between them. Some of the tables are not connected to other tables, and are therefore not connected with lines.


## Source code
Our code is stored in a Git repository hosted on GitHub. Here are the links:
* Back-end: https://github.com/IDATT2106-group5/Backend
* Front-end: https://github.com/IDATT2106-group5/Frontend

**Documentation**

The back-end of our application has been thoroughly documented with javadoc, which provides a comprehensive understanding of the code. For complex logic, we have included inline comments to give further explanation. The front-end of our application has been documented with JSdoc. 

**Generate documentation**

To generate the documentation in the back-end, first delete the target folder in the root of the project. Then run the following command in the terminal:

<pre>mvn javadoc:javadoc</pre>

To open a page showing the documentation, run the following command:

<pre>target/reports/apidocs/index.html</pre>

![image](https://github.com/user-attachments/assets/e2d9b328-75a1-4ff5-9d20-bc1f4575db8d)
On this page you can read the documentation.


## Installation
### Back-end

1. Clone Krisefikser:

<pre>git clone https://github.com/IDATT2106-group5/Backend.git</pre>

In order for the application to work, the .env file is needed. Please ask the developer team for the .env file, and place it at the root of the back-end.

2. Navigate to Backend:

<pre>cd Backend</pre>

3. Install dependencies:

<pre>mvn clean install</pre>

4. Run the application:

<pre>mvn spring-boot:run</pre>

You can also run the back-end using Docker. Read the README file in the root of the back-end for more information.


### Front-end
1. Clone Krisefikser front-end:
<pre>git clone https://github.com/IDATT2106-group5/Frontend.git</pre>

2. Navigate to Front-end:
<pre>cd Frontend</pre>

3. Install dependencies:
<pre>npm install</pre>

4. Run the application:
<pre>npm run dev</pre>

## CI and testing
### Back-end
**CI**

For continuous integration, we are using GitHub Actions. Before anything is merged into either the dev- or main-branch, our back-end pipeline runs automatically to:
- Build the application
- Run the tests (part of the build)
- Perform an OWASP dependency check to detect known unsecure dependencies

This ensures that new code does not break the build, that the tests pass, and that dependencies remain secure. 

**Tests**

We have comprehensive unit tests for our back-end. Our test coverage is the following:
![image](https://github.com/user-attachments/assets/aa45eff4-2b8b-455c-9a4d-fddc5202f1fd)

We have written tests for the following:
- Controller classes
- Config classes
- Security classes
- Service classes

We have not written tests for the following:
- DTO classes
- Entity classes
- Repositories

To run the tests, run the following command:

<pre>mvn test</pre>


### Front-end
For front-end we have used unit tests to test the stores and services, while using cypress test for views. We didnt feel like it was necessary to tests the components since they are used in the view and many of them are imported using ShadCN. 
We have written tests for the following:
- Stores
- Services
- Views

We have not writtens tests for the following: 
- Components

The line coverage is 26,7% because we are not testing the views with unit tests and it checks config files as well as component files as well, which we are not testing. 
![image](https://github.com/user-attachments/assets/306c77d9-281e-4a1e-b987-8078c8e8bb30)

To run unit tests with Vitest:

<pre>npm run test:unit</pre>

To run E2E tests in Cypress GUI mode:

<pre>npm run test:e2e:dev</pre>

To run E2E tests in Cypress headless mode:

<pre>npm run test:e2e</pre>


## Security
Our system uses JWT-based authentication to ensure that only logged in users can access protected parts of the application. We have protected our endpoints in the following ways:

- Method level security for endpoints intended for admins, so that only logged in admin users can access them. 
- For endpoints intended for the current user or the current user's household, we authenticate the user with the JWT, ensuring for example that users  can't access other user's information.

All of our application secrets are kept in the .env file, ensuring that sensitive information is not pushed to GitHub. Furthermore, before anything is merged into dev or main, our pipeline runs an OWASP dependency check, ensuring our dependencies are not vulnerable.  





















