## 1. Project Folder Structure
###  SAdmin Frontend


```plaintext
sadmin
├── .env
├── README.md
├── package.json
├── postcss.config.js
├── public
│   ├── images
│   │   ├── favicons
│   │   │   ├── ...
│   │   │   ├── favicon.ico
│   │   │   └── ...
│   │   └── logo
│   │       ├── ...
│   │       ├── swatpro-logo.png
│   │       └── ...
│   └── index.html
├── src
│   ├── App.jsx
│   ├── config
│   │   ├── appConfig.js
│   │   └── tapiConfig.js
│   ├── features
│   │   ├── layout
│   │   │   └── components
│   │   │       ├── LoginFooter.jsx
│   │   │       └── LoginHeader.jsx
│   │   ├── login
│   │   │   ├── components
│   │   │   │   └── LoginForm.jsx
│   │   │   ├── containers
│   │   │   │   └── LoginPage.jsx
│   │   │   ├── hooks
│   │   │   │   └── useAuth.js
│   │   │   ├── models
│   │   │   ├── redux
│   │   │   │   ├── authSlice.js
│   │   │   │   └── index.js
│   │   │   ├── routes
│   │   │   ├── services
│   │   │   │   └── authService.js
│   │   │   └── styles
│   │   └── shared
│   │       ├── hooks
│   │       │   └── useFetch.js
│   │       └── services
│   │           └── apiService.js
│   ├── index.jsx
│   ├── routes.jsx
│   ├── store
│   │   └── store.js
│   └── styles
│       ├── global.css
│       └── tailwind.css
└── tailwind.config.js


## 2.  Explanation of Project Structure
* **.env:** Environment variables for the project.

* **README.md:** Documentation for the project.

* **package.json:** Contains project dependencies and scripts.

* **postcss.config.js:** Configuration for PostCSS, used by Tailwind CSS.

* **public:** Contains static assets like images and the main HTML template (index.html).

* **src:** The source code for the project.

* **App.jsx:** The root component of the application.

* **config:** Configuration files for the application.

* **appConfig.js:** General configuration settings.

* **tapiConfig.js:** Configuration for the API.

* **features:** Contains all feature-specific code, organized by feature.

* **layout:** Components related to the layout of the application.

* **components:** Reusable components related to layout.

* **LoginFooter.jsx:** Footer component for the login page.

* **LoginHeader.jsx:** Header component for the login page.

* **login:** Contains all code related to the login feature.

* **components:** Reusable components for the login feature.

* **LoginForm.jsx:** The form component for logging in.

* **containers:** Container components for the login feature.

* **LoginPage.jsx:** The main login page component.

* **hooks:** Custom hooks for the login feature.

* **useAuth.js:** Hook for managing authentication state.

* **models:** Data models related to the login feature (if any).

* **redux:** Redux-related code for the login feature.

* **authSlice.js:** Slice for managing authentication state.

* **routes:** Routes related to the login feature (if any).

* **services:** Services related to the login feature.

* **authService.js:** Service for handling authentication requests.

* **styles:** Styles specific to the login feature.

* **shared:** Shared code that can be used across different features.

* **hooks:** Custom hooks that can be used across the application.

* **useFetch.js:** Hook for making API requests.

* **services:** Shared services.

* **apiService.js:** Service for making API requests.

* **index.jsx:** Entry point for the React application.

* **routes.jsx:** Defines the routes for the application.

* **store:** Redux store configuration.

* **store.js:** Configures the Redux store.

* **styles:** Global styles for the application.

* **global.css:** Global CSS styles.

* **tailwind.css:** Tailwind CSS styles.

* **tailwind.config.js:** Configuration for Tailwind CSS.


## Work/Call Flow 
1. **sadmin/public/index.html:**
The main HTML file that gets served. Contains a root <div> 
with an id of root where the React application will be mounted.

2. **sadmin/src/index.jsx:**
Entry point for the React application. It imports the necessary modules and renders the App component into the root div defined in index.html using ReactDOM.render.

3. **sadmin/src/App.jsx:**
The root component of the application. It renders the AppRoutes component which contains the route definitions for the application.

4. **sadmin/src/routes.jsx:**
Defines the routes for the application using react-router-dom. Sets up the Router and Routes, defining which component should be rendered for each route.
For example, renders the LoginPage component when the URL path is /login.

5. **sadmin/src/features/login/containers/LoginPage.jsx:**
The main container component for the login page. Renders the LoginForm component within a styled container.

6. **sadmin/src/features/login/components/LoginForm.jsx:**
The form component for logging in. Includes the form fields and handles the form submission.
Example Call Flow for a Login Request

7. **User navigates to /login:**
The browser loads index.html, which contains the root div.
index.jsx mounts the App component into the root div.
App.jsx renders the AppRoutes component.
AppRoutes matches the /login route and renders the LoginPage component.
User submits the login form:



The LoginForm component captures the form submission event.
The form data is passed to the useAuth hook, which handles the login logic.
The useAuth hook calls the authService to send a login request to the API.
API response:


