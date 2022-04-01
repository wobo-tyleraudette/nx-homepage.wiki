## High level library file structure
```
📦libs
 ┣ 📂homepage-api
 ┃ ┣ 📂api
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂azure
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜secrets.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜secrets.ts
 ┃ ┃ ┃ ┃ ┣ 📂core
 ┃ ┃ ┃ ┃ ┃ ┣ 📂interceptors
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜logging.interceptor.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜logging.interceptor.ts
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜transform.interceptor.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜core.module.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┃ ┣ 📂health-check
 ┃ ┃ ┃ ┃ ┃ ┣ 📜health-check.controller.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜health-check.controller.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜health-check.module.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.controller.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.controller.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.module.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜user.transform.ts
 ┃ ┃ ┃ ┃ ┗ 📂wobo-auth
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜proxy.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜proxy.ts
 ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┗ 📂data
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┗ 📜data.module.ts
 ┃ ┃ ┃ ┗ 📜index.ts
 ┣ 📂homepage-app
 ┃ ┣ 📂store
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂homepage-app
 ┃ ┃ ┃ ┃ ┃ ┣ 📜homepage-app-state.initial.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜homepage-app-state.interface.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜homepage-app.reducer.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜homepage-app.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜homepage-app.store.ts
 ┃ ┃ ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.slice.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜user.slice.ts
 ┃ ┃ ┃ ┃ ┗ 📜api.service.ts
 ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┗ 📂ui
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┗ 📂components
 ┃ ┃ ┃ ┃ ┃ ┗ 📂user
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂__snapshots__
 ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜user.spec.tsx.snap
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜user.module.scss
 ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📜user.spec.tsx
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜user.tsx
 ┃ ┃ ┃ ┗ 📜index.ts
 ┣ 📂shared
 ┃ ┣ 📂interfaces
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┗ 📜user.interface.ts
 ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┣ 📂ui
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📜shared-ui.module.scss
 ┃ ┃ ┃ ┃ ┣ 📜shared-ui.spec.tsx
 ┃ ┃ ┃ ┃ ┗ 📜shared-ui.tsx
 ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┗ 📂utils
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂test-helpers
 ┃ ┃ ┃ ┃ ┃ ┣ 📜axios.mock.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜cats.controller.mock.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜cats.module.mock.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜index.ts
 ┃ ┃ ┃ ┃ ┗ 📂wobo-logger
 ┃ ┃ ┃ ┃ ┃ ┣ 📜wobo-logger.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜wobo-logger.ts
 ┃ ┃ ┃ ┗ 📜index.ts
```