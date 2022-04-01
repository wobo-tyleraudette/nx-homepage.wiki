# Local Setup 
See [getting started](https://github.com/wobo-tyleraudette/nx-homepage/wiki/Getting-Started) to get you apps up and running
# Generators:
See [Generators](https://github.com/wobo-tyleraudette/nx-homepage/wiki/Generators) to quickly create components, stores, etc.
# Code Organization & Naming Conventions
## Apps and Libs
* Apps configure dependency injection and wire up libraries. They should not contain any components, services, or business logic.
* Libs contain services, components, modules, utilities, etc. They have well-defined public API.
* A typical Nx workspace has many more libs than apps, so pay especially careful attention to the organization of the libs directory.

## File structure overview
* Notice that the app folders are extremely lightweight, almost all logic lives in libs
* See the specific [libraries page](https://github.com/wobo-tyleraudette/nx-homepage/wiki/Libraries) for details & data flows
```
📦apps
 ┣ 📂homepage-app
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┣ 📜app.module.scss
 ┃ ┃ ┃ ┣ 📜app.spec.tsx
 ┃ ┃ ┃ ┣ 📜app.tsx
 ┃ ┃ ┃ ┗ 📜nx-welcome.tsx
 ┃ ┃ ┣ 📜index.html
 ┃ ┃ ┣ 📜main.tsx
 ┃ ┃ ┣ 📜polyfills.ts
 ┃ ┃ ┗ 📜styles.scss
 ┣ 📂homepage-app-e2e
 ┣ 📂homepage-api
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂app
 ┃ ┃ ┃ ┣ 📜app.controller.spec.ts
 ┃ ┃ ┃ ┣ 📜app.controller.ts
 ┃ ┃ ┃ ┣ 📜app.module.ts
 ┃ ┃ ┃ ┣ 📜app.service.spec.ts
 ┃ ┃ ┃ ┗ 📜app.service.ts
 ┃ ┃ ┗ 📜main.ts
📦libs
 ┣ 📂api 
 ┣ 📂data #db access (used by homepage-api)
 ┣ 📂models #data models (shared)
 ┣ 📂interfaces #interfaces (shared)
 ┣ 📂store #redux store (used by homepage-app)
 ┣ 📂ui #react components (used by homepage-app)
 ┣ 📂utilities #(shared)
📦libs
 ┣ 📂homepage-api #code only used by homepage-api
 ┃ ┣ 📂api #modules which handle http requests
 ┃ ┗ 📂data #db access
 ┣ 📂homepage-app #code only used by homepage-app
 ┃ ┣ 📂store #redux store
 ┃ ┗ 📂ui #react components
 ┣ 📂shared #code which can be shared between multiple apps - all these libs are publishable
 ┃ ┣ 📂interfaces #interfaces
 ┃ ┣ 📂ui #react components
 ┃ ┗ 📂utils #utility functions
```

