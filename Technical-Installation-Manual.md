## Introduction:

The system is built using an Angular frontend and a Spring Boot backend. It leverages the power of Angular for the user interface and Spring Boot to handle server-side processing. UI components are carefully designed using Ionic, while Tailwind CSS adds finesse to our styling needs, creating a visually appealing and intuitive interface. The backend is fortified with Amazon AWS services like Cognito, S3, and DynamoDB, among others, providing a secure and scalable foundation for the system.


## Prerequisites:
Before proceeding with the installation, ensure you have the following software installed:

### Frontend:
#### Node.js: 

* Install Node.js from the official website: [Node.js Download](https://nodejs.org/en/download).

### Backend:
#### Java:

* Install Java from the official Oracle website: [Java Download](https://www.oracle.com/za/java/technologies/downloads/#java17).


## Installation:
To install the system, follow the step-by-step instructions specific to your operating system. Ensure that all prerequisites are met before proceeding with the installation. 

#### Git Installation
Simply download the Repository found at this link: [Repo](https://github.com/COS301-SE-2023/FridgeToPlate)

Ensure that you have Git installed. You may download Git from the official website found at this link: [Git](https://git-scm.com/).

Subsequently, clone the Repository. This is done by opening the terminal, navigating to the directory where you want to store the project's code. Use the git clone command followed by the repository URL to create a local copy of the repository on your machine. The command should be:

```bash
git clone https://github.com/COS301-SE-2023/FridgeToPlate.git
```

Once the download is complete, you will have a local copy of the project.

#### Node Module Installation
In order to run the application, you will need to have node modules installed. Execute the following command to install all node modules:
```bash
npm install
```


## Deployment/Running:

### Deployment
The deployment process is automatically triggered upon merging into the main and dev branches of the project repository. The deployment workflow harnesses the power of GitHub Actions, facilitating efficient releases of new features and updates. The website is hosted on an Amazon S3 bucket, while the backend is served by an EC2 instance. However, it is essential to note that the system can be deployed on any static hosting platform and server-oriented backend, providing flexibility and scalability for future enhancements.


### Running
To run the system, execute the following commands in consecutive order:

#### For the API:
```bash
npm run start:api
```

#### For the APP:
```bash
npm run start:app:dev
```


## User Manual

For comprehensive guidelines on how to utilize the system to its fullest potential, refer to the [user manual](https://linktr.ee/fridgetoplate).

## Versions:

The system is built using the following versions of software:

* Spring boot (3.0.6)
* Angular (15.9.2)
* Java (17)
* Node (^16)