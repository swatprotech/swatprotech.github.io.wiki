## 1. Project Folder Structure or Architecture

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
│   │   │   ├── models
│   │   │   ├── redux
│   │   │   ├── routes
│   │   │   ├── services
│   │   │   └── styles
│   │   └── shared
│   │       ├── hooks
│   │       │   ├── useAuth.js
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

```

