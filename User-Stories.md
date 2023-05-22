## User Stories Overview
For the system FridgeToPlate, the User stories would be from the perspective of the **end-user**.


The **end-user** in this regard would be the actor that will be using the application as per the business requirements. That is, for the purposes of generating a recipe from the food ingredients available within their inventory.

### The end-user will use the application as such:


1. The user authenticates their identity using the Authentication subsystem depending on if they have already registered their details on the system (Login functionality) or if they are creating a new account (Signup functionality)


2. Upon successful authentication they will be granted access to the rest of the system. Wherein they would be able to edit their preferences and available ingredients using the Profile Management subsystem as well as the Recommendation management subsystem.
 
3. The user would also be able to get generic recommendations not based on their available ingredients. As well as use the Recommendation Management subsystem to perform a step-by-step process to generate a recipe based on their preferences as well as the available ingredients.
 
4. Upon the successful generation of a set of tailored recipes, the user can then click the recipe to start the process of preparing the recipe or save it to their profile to do so at a later time or share.

As per use case diagrams, the user stories would be as follows for each subsystem:

## User Stories

### Authentication
1. As an end user, I would like to be able to sign up on the platform so that I can have my credentials and preferences stored on the system and access them when I use the system.
1. As an end user, I would like to be able to login on the platform so that I can access my credentials and preferences stored on the system when I use it.
1. As an end user, I would like to be able to logout from my profile on the platform so that I can have my credentials and preferences  securely stored on the system and access them when I next use the system.

### Profile Management
1. As an end user, I would like to be able to view my favorite recipes so that I can access them whenever convenient for me.

1. As an end user, I would like to be able to edit my personal preferences so that I can have a personalized experience using the application.

1. As an end user, I would like to be able to edit my user details so that I can have my credentials up to date with my current details.

### Recommendation Management
1. As an end user, I would like to be able to add ingredients available in my inventory so that I can be able to get recipes that are tailored to my available ingredients.

1. As an end user, I would like to be able to get suggested recipes based on my preferences and ingredients so that I can prepare the recipe or save it for later should I wish.

1. As an end user, I would like to be able to filter suggested recipes so that I can better choose recipes based on other criteria.

### Recipe Creation Management
1. As an end user, I would like to be able to add a custom recipe to the platform so that I can share my recipe with other users and explore 
other users’ recipes.

1. As an end user, I would like to be able to add and edit recipe steps so that I can instruct other users how to prepare the recipe.

1. As an end user, I would like to be able to upload recipe images to accompany custom recipes so that I can show other user’s the intended outcome of the recipe.