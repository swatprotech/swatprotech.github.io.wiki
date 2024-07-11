l. Project Structure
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
