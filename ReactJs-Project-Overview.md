## 1. Project Folder Structure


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
**.env:** Environment variables for the project.

**README.md:** Documentation for the project.

**package.json:** Contains project dependencies and scripts.

**postcss.config.js:** Configuration for PostCSS, used by Tailwind CSS.

**public:** Contains static assets like images and the main HTML template (index.html).

**src:** The source code for the project.

**App.jsx:** The root component of the application.

**config:** Configuration files for the application.

**appConfig.js:** General configuration settings.

**tapiConfig.js:** Configuration for the API.

**features:** Contains all feature-specific code, organized by feature.

**layout:** Components related to the layout of the application.

**components:** Reusable components related to layout.

**LoginFooter.jsx:** Footer component for the login page.

**LoginHeader.jsx:** Header component for the login page.

**login:** Contains all code related to the login feature.

**components:** Reusable components for the login feature.

**LoginForm.jsx:** The form component for logging in.

**containers:** Container components for the login feature.

**LoginPage.jsx:** The main login page component.

**hooks:** Custom hooks for the login feature.

**useAuth.js:** Hook for managing authentication state.

**models:** Data models related to the login feature (if any).

**redux:** Redux-related code for the login feature.

**authSlice.js:** Slice for managing authentication state.

**routes:** Routes related to the login feature (if any).

**services:** Services related to the login feature.

**authService.js:** Service for handling authentication requests.

**styles:** Styles specific to the login feature.

**shared:** Shared code that can be used across different features.

**hooks:** Custom hooks that can be used across the application.

**useFetch.js:** Hook for making API requests.

**services:** Shared services.

**apiService.js:** Service for making API requests.

**index.jsx:** Entry point for the React application.

**routes.jsx:** Defines the routes for the application.

**store:** Redux store configuration.

**store.js:** Configures the Redux store.

**styles:** Global styles for the application.

**global.css:** Global CSS styles.

**tailwind.css:** Tailwind CSS styles.

**tailwind.config.js:** Configuration for Tailwind CSS.
