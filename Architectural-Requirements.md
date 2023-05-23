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

## Design Patterns

* **Observer Pattern**: This pattern is used to model the changing state of the Profile state, toalert necessary parties affected by the Profile state.
* **Command Pattern**: This pattern is used to model 2 sub-system, namely: (1) Authentication and (2) Recipe Recommendation sub-systems
* **Strategy Pattern**: This pattern is used to model the Search sub-syste; being able to search by different type of methods
* **Factory Method Pattern**: Used to model the creation of recipes.
* **State Pattern**: This pattern is used in conjuction with the **Factory Pattern** to know for which dietary plan to create a recipe; The states are then the various dietary plans
* **Decorator Pattern**: This model the functionality of Review and favourites; these are the addons added as the recipes are viewed or displayed
* **Proxy Pattern**: This pattern is used to model the manner of access to the database, which is through the APIs
* **Façade Pattern**: This provides are gentle user interface and makes the user experience seamless.
* **Singleton Pattern**: This is used to model the Database; only a single instance of the database should be running when the system is operational
* **Memento Pattern**: This pattern is used to model the persistence of data to the database and how such is handled.

## Constraints