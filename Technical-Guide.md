# Technical Documentation

The Operational Analytics front end is a single page application written in React and Typecript. 

## Getting started

### APPLICATION (DYNAMIC) PAGES

Any dynamic pages should be created and edited in the Front End Repository in the ```src/pages``` directory.

### INSTALLLING PACKAGES

If you are adding any pages and need to install packages run the following command: 
```bash
npm install <package-name>
```

### SERVING/RUNNING THE PAGE

To run the application locally, clone the repository and run
```bash
npm run start
```

This will spin up a development server hosted on port 3000, so to view the site you can go to: 
http://localhost:3000/login

Whenever you make a change, the page will auto reload with those changes applied. 


## Primary Dependencies

This application uses the following packages:

### Axios
Axios is being used to handle calls to the API.

### Bootstrap
Bootstrap is a css framework that is being used to help in the styling of components.

### Chart.js
Chart.js is used to create dynamic charts to display student analytics.

### Js-cookie
Js-cookie provides the application with simple access to cookies, which are used to handle user authenitcation.

### React
React is a javascript library that is used to create user interfaces.

### React-data-table-component
React-data-table-component is used to create simple, dynamic tables that can be sorted and customized.

### React-dom
React-dom is required for React to interact with the DOM.

### Typescript
Typescript adds optional types to Javascript to ensure cleaner code.

## Frontend Structure

The Frontend repository contains the package.json and package-lock.json files that contain information on what packages the web application uses.

### SRC DIRECTORY 
The src directory contains two directories along with the following files: 
* ```App.tsx```: Contains the code to display the web application 
* ```index.tsx```: Serves as an entry point for the application, has routes to display the appropriate pages based on which url path is entered.
* ```Interfaces.tsx```: Code to define interfaces used as templates for objects that are used in components and/or saving data grabbed from the database. 

**components directory** 

Components: 
* ```ActivityLogTable.tsx``` : Page used to create the activity log table, data that is passed in is then populated into the table with the format specified. Expects data to be in ActivityLogTableProps format (defined in the interfaces.tsx)
* ```BarChart.tsx``` : Page used to create the bar chart, uses the GraphData interface to take in data in a specified format (labels & dataset).
* ```ClassBarChart.tsx``` : Page used to create the bar chart with data, data that is passed in is then populated into the table with the format specified. Uses the GraphData interface to take in data in a specified format (labels & dataset).
* ```ClassTable.tsx``` : Page used to create a table for the classes. Formats table to take in data and populate the table with the appropriate information (settings labels and setting url link for each class). Expects data to be in ClassInfo format (defined in interfaces.tsx file). 
* ```DonutChart.tsx``` : Page used to create a donut chart. Sets the appropriate fields for a specified format. Ready to take in data and populate the donut chart. 
* ```Navbar.tsx``` : Creates the Navigation bar for the website. Makes a call to the api to grab a list of classes for the user to display as dropdown under Classes and grab a list of notifications for the user to show under the bell. Validates that the user is logged in and if the user is a professor admin to display the appropriate nabber buttons. Also has functionality to handle logging out. 
* ```RecentLogTable.tsx``` : Page used to create the recent log table, ready to take in data and populate table. Expects data to be in LogTableProps format (defined in interfaces.tsx).
* ```StudentTable.tsx``` : Page used to create the student table, ready to take in data and populate table. Expects data to be in Student format (defined in interfaces.tsx).

**pages directory**
* ```Activitylog.tsx``` : Page to create the Activity Log page.
* ```Class.tsx``` : Page to create a class page for 1 class. 
* ```Classes.tsx``` : Page to create the Classes page.
* ```Feedback.tsx``` : Page to create the Feedback page.
* ```Home.tsx``` : Page to create the Home page.
* ```Login.tsx``` : Page to create the login page. Allows the user to enter their username and password, validates it and redirects them to the home page (if successful login) or back to the login page with an error message. Determines if the user is a professor or admin. 

**styles directory**
* ```classTable.tsx``` : Used in ```ActivityLogTable.tsx```, ```ClassTable.tsx```, ```RecentLogTable.tsx```, and ```StudentTable.tsx```
* ```feedback.css``` : Used in ```Feedback.tsx```
* ```login.css``` : Used in ```Login.tsx```
* ```navbar.css``` : Used in ```Navbar.tsx``` 
* ```recentActivity.css``` : Used in ```Classes.tsx``` and ```Home.tsx```


### PUBLIC DIRECTORY

The public directory contains any images that the web application uses such as the logo. 

Also contains ```index.html``` that sets the html template and creates the div containing the root for the project. 