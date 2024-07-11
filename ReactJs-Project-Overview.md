## 1. Project Folder Structure or Architecture

```plaintext

sadmin
├── .env
├── README.md
├── package.json
├── postcss.config.js
├── public
│   └── index.html
├── src
│   ├── App.jsx
│   ├── config
│   │   ├── appConfig.js
│   │   └── tapiConfig.js
│   ├── features
│   │   ├── layout
│   │   ├── login
│   │   │   ├── components
│   │   │   ├── containers
│   │   │   │   └── LoginPage.jsx
│   │   │   ├── hooks
│   │   │   ├── models
│   │   │   ├── redux
│   │   │   ├── routes
│   │   │   ├── services
│   │   │   └── styles
│   │   ├── shared
│   │   │   ├── hooks
│   │   │   │   ├── useAuth.js
│   │   │   │   └── useFetch.js
│   │   │   └── services
│   │   │       └── apiService.js
│   │   └── users
│   ├── index.jsx
│   ├── routes.jsx
│   ├── store
│   │   └── store.js
│   └── styles
│       ├── global.css
│       └── tailwind.css
└── tailwind.config.js

```

