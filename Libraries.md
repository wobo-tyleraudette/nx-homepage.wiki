## Generators
(`--dry-run` shows preview only)

## React
* **Create React Component:** `nx g @nrwl/react:component --project ui --dry-run`
* **Create React Hook:** `nx g @nrwl/react:hook --project ui --dry-run`
## Redux
* **Create Redux Slice:** `nx g @nrwl/react:redux --project store --name ${slice name} `--dry-run
## Nest
* **Create Nest Class:** `nx g @nrwl/nest:class --project api --dry-run`
* **Create Nest Controller:** `nx g @nrwl/nest:controller --project api --dry-run`
* **Create Nest Interceptor:** `nx g @nrwl/nest:interceptor --project api --dry-run`
* **Create Nest Module:** `nx g @nrwl/nest:module --project api --dry-run`

```
📦libs
 ┣ 📂api
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂core
 ┃ ┃ ┃ ┃ ┣ 📂interceptors
 ┃ ┃ ┃ ┃ ┃ ┣ 📜logging.interceptor.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜transform.interceptor.ts
 ┃ ┃ ┃ ┃ ┗ 📜core.module.ts
 ┃ ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┃ ┣ 📜user.controller.spec.ts
 ┃ ┃ ┃ ┃ ┣ 📜user.controller.ts
 ┃ ┃ ┃ ┃ ┣ 📜user.module.ts
 ┃ ┃ ┃ ┃ ┣ 📜user.service.spec.ts
 ┃ ┃ ┃ ┃ ┗ 📜user.service.ts
 ┃ ┃ ┃ ┣ 📜api.spec.ts
 ┃ ┃ ┃ ┗ 📜api.ts
 ┃ ┃ ┗ 📜index.ts
 ┣ 📂models
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜models.spec.ts
 ┃ ┃ ┃ ┣ 📜models.ts
 ┃ ┃ ┃ ┗ 📜user.interface.ts
 ┃ ┃ ┗ 📜index.ts
 ┣ 📂store
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┃ ┣ 📜user.slice.spec.ts
 ┃ ┃ ┃ ┃ ┗ 📜user.slice.ts
 ┃ ┃ ┃ ┗ 📂webapp-react-root
 ┃ ┃ ┃ ┃ ┣ 📜webapp-react-root-state.initial.ts
 ┃ ┃ ┃ ┃ ┣ 📜webapp-react-root-state.interface.ts
 ┃ ┃ ┃ ┃ ┣ 📜webapp-react-root.reducer.ts
 ┃ ┃ ┃ ┃ ┗ 📜webapp-react-root.store.ts
 ┃ ┃ ┗ 📜index.ts
 ┣ 📂ui
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┃ ┗ 📂user
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.module.scss
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.spec.tsx
 ┃ ┃ ┃ ┃ ┃ ┗ 📜user.tsx
 ┃ ┃ ┃ ┣ 📜ui.module.scss
 ┃ ┃ ┃ ┣ 📜ui.spec.tsx
 ┃ ┃ ┃ ┗ 📜ui.tsx
 ┃ ┃ ┗ 📜index.ts
 ┣ 📂utilities
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┣ 📜utilities.spec.ts
 ┃ ┃ ┃ ┗ 📜utilities.ts
 ┃ ┃ ┗ 📜index.ts
```