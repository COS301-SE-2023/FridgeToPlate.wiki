## Quality Requirements
* **Performance:** Responsive for most user devices
* **Security:** Data stored securely and encrypted where necessary
* **Privacy:** The app must adhere to privacy regulations
* **Availability:** Minimal downtown
* **Reliability:** All actions performed by the user perform the results intended
* **Usability:** Natural user experience, where new users easily understand the application
* **Maintainability:** The app should be modular for easy updates and modifications
* **Scalability:** Able to handle a high volume of concurrent users without slowdown
* **Compatibility:** Usable across most user devices

## Architectural Patterns
* **Three-tier:** 
* **Service-oriented:** 
* **MVC:**
* **Publish-subscribe:**
* **Component-based Development:**
* **Database-centric:**

## Design Patterns

* **Observer Pattern**: This pattern is used to model the changing state of the Profile state, and to alert necessary parties affected by the Profile state.
* **Command Pattern**: This pattern is used to model 2 sub-systems, namely: (1) Authentication and (2) Recipe Recommendation sub-systems
* **Strategy Pattern**: This pattern is used to model the Search sub-syste; being able to search by different type of methods
* **Factory Method Pattern**: Used to model the creation of recipes.
* **State Pattern**: This pattern is used in conjuction with the **Factory Pattern** to know for which dietary plan to create a recipe; The states are then the various dietary plans
* **Decorator Pattern**: This model the functionality of Review and favourites; these are the add-ons added as the recipes are viewed or displayed
* **Proxy Pattern**: This pattern is used to model the manner of access to the database, which is through the APIs
* **Façade Pattern**: This provides a gentle user interface and seamless user experience.
* **Singleton Pattern**: This is used to model the Database; only a single instance of the database should be running when the system is operational
* **Memento Pattern**: This pattern is used to model the data persistence in the database and how much is handled.

## Constraints

## Technology Choices
### Frontend
Angular:
* **Overview:**
* **Pros:**
* **Cons:**

React:
* **Overview:**
* **Pros:**
* **Cons:**

Ionic:
* **Overview:**
* **Pros:**
* **Cons:**

### Backend
NestJS:
* **Overview:**
* **Pros:**
* **Cons:**

Django:
* **Overview:**
* **Pros:**
* **Cons:**

Spring Boot:
* **Overview:**
* **Pros:**
* **Cons:**

### Database
MySQL:
* **Overview:**
* **Pros:**
* **Cons:**

DynamoDB:
* **Overview:**
* **Pros:**
* **Cons:**

AWS RDS:
* **Overview:**
* **Pros:**
* **Cons:**

### Final Tech Stack
* **Frontend:** Angular
* **Backend:** Spring Boot
* **Database:** DynamoDB