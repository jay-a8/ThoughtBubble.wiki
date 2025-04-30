
<img width="924" alt="Screenshot 2025-04-30 at 2 53 15 PM" src="https://github.com/user-attachments/assets/2b041d82-7590-46a7-9d27-443dd4c009af" />


## Class-Level Design
Legend:

Red - Main class

Blue - Baseline classes

Purple - Singleton/Helper classes

Green - UI controller objects

## Main Class 

App - Initializes our app, by loading up the main JavaFX scene and puts the created user into our singleton SessionManager which is an aggregation of the user class and explains the association with the User class. 


## Baseline Classes 

+ User - The heart of our application, as it stores all of the information pertaining to a user (name, email, password, mood, etc). The user can manipulate all of their attributes, and the users can also be an object of the Group class. 

+ Group - The group class is where User objects are collected and their data is shared with one another.

+ Event - A dependency of the EventSceneController, holding the calendar data for persistent events that are created by users but whose operations are associated with groups.

## Singleton Classes

+ SessionManager - Called once within the JavaFX Controller classes and facilitates the passing of objects (particularly Users, Groups, and Events) between pages of the application. 

+ CSVHelper - Acts as a dependency for the Chart and collects the data passed from the User to the Chart and writes them to a CSV file. It also reads from previously generated files to allow users to see their past data. 

+ MoodEntry - Holds all the data for a specific user, only one per user is instantiated and updated. It is a dependency of the CSVHelper as the information it holds is passed into the CSVHelper for storage and processing.
 

## Controller Classes

JavaFX specific classes that setup the user interface and perform the operations for each specific page in the application. 
