## File Structure
```
📦store
 ┣ 📂src
 ┃ ┣ 📂lib
 ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┣ 📜user.slice.spec.ts
 ┃ ┃ ┃ ┗ 📜user.slice.ts
 ┃ ┃ ┣ 📂webapp-react-root
 ┃ ┃ ┃ ┣ 📜webapp-react-root-state.initial.ts
 ┃ ┃ ┃ ┣ 📜webapp-react-root-state.interface.ts
 ┃ ┃ ┃ ┣ 📜webapp-react-root.reducer.ts
 ┃ ┃ ┃ ┗ 📜webapp-react-root.store.ts
 ┃ ┃ ┗ 📜api.service.ts
 ┃ ┗ 📜index.ts
```
Stores utilize Redux Slices: https://redux-toolkit.js.org/api/createslice