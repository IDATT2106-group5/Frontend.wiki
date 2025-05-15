## Architecture
![image](https://github.com/user-attachments/assets/0ba99faf-2de2-4017-b3be-2f5b1900d608)
Our architecture entails a front-end application, a RESTful back-end application, and a MySQL database. The front-end is built using Vue.js, and the back-end is built using Java, Spring Boot and Maven. Our database is hosted on Google Cloud.

### Front-end
The front-end application is built using the javascrip framework Vue.js. We chose Vue because of its component based system and ease of use. Our project configuration also uses vite for a fast build process.

### Back-end
Our back-end application is programmed using Java. We use Maven, a build automation tool for java projects, to manage the project's dependencies. Lastly, we use Spring Boot to implement our RESTful API.

### Database
We use a MySQL database to store and manage our system's data. To streamline development and ensure reliability, our database is hosted on Google Cloud, which includes tools for managing the database, including backups and security features.

## Project structure
### Back-end
![image](https://github.com/user-attachments/assets/5a272109-eb3e-436a-ad90-ac9e378db6ba)
![image](https://github.com/user-attachments/assets/f1ff852e-8b90-4202-8220-d8b03f1c7d06)

### .github
The directory containing the pipeline for the back-end

#### src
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

#### test
This directory contains the application's unit and integration tests. 

#### pom.xml
This file contains the external dependencies used by the back-end.

### Front-end
![image](https://github.com/user-attachments/assets/4d21fe40-e2a2-4a81-bd2b-a1ac6d0f802c)
![image](https://github.com/user-attachments/assets/efdd8486-2cce-4581-ad5f-db88825d692f)

### .github
The directory containing the pipeline for our frontend

### cypress
The directory containing the end-to-end cypress tests

### src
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

### tests/unit
The directory containing the unit tests

## Class diagram
This class diagram was created with Intellij. It shows all of our classes and its methods in the back-end. 
![image](https://github.com/user-attachments/assets/44bd27b5-151a-4817-9c18-825c91c5f39f)







