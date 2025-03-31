
<img width="941" alt="Software Design" src="https://github.com/user-attachments/assets/b971300e-6dcd-4659-80c4-7660fb29d7f0" />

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

+ Chart - All data storage is to be offhanded to the Chart class which institutes a singleton CSVHelper. It will hold the moodData of a particular user and assigns the colors to them 

+ Group - The group class is where User objects are collected and their data is shared with one another.

## Singleton Classes

+ SessionManager - Called once within the JavaFX Controller classes and facilitates the passing of objects (particularly Users) between pages of the application. 

+ CSVHelper - Acts as a dependency for the Chart and collects the data passed from the User to the Chart and writes them to a CSV file. It also reads from previously generated files to allow users to see their past data. 

+ Event - A dependency of the EventSceneController, holding the calendar data for persistent events that are created by users. 

## Controller Classes

JavaFX specific classes that setup the user interface and perform the operations for each specific page in the application. 
