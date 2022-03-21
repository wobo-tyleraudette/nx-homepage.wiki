## File Structure
```
📦store
 ┣ 📂src
 ┃ ┣ 📂lib
 ┃ ┃ ┣ 📂homepage-app
 ┃ ┃ ┃ ┣ 📜homepage-app-state.initial.ts
 ┃ ┃ ┃ ┣ 📜homepage-app-state.interface.ts
 ┃ ┃ ┃ ┣ 📜homepage-app.reducer.ts
 ┃ ┃ ┃ ┗ 📜homepage-app.store.ts
 ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┣ 📜user.slice.spec.ts
 ┃ ┃ ┃ ┗ 📜user.slice.ts
 ┃ ┃ ┗ 📜api.service.ts
 ┃ ┗ 📜index.ts
```
Stores utilize Redux Slices: https://redux-toolkit.js.org/api/createslice