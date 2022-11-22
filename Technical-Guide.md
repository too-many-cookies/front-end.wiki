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
The src directory contains the following files: 
* App.tsx
* Index.tsx
* Interfaces.tsx

**components directory** 

Components: 
* ActivityLogTable.tsx
* BarChart.tsx
* ClassesBarChart.tsx
* ClassTable.tsx
* DonutChart.tsx
* Navbar.tsx
* RecentLogTable.tsx
* StudentTable.tsx

**pages directory**
* Activitylog.tsx
* Class.tsx
* Classes.tsx
* Feedback.tsx
* Home.tsx
* Login.tsx

**styles directory**


### PUBLIC DIRECTORY