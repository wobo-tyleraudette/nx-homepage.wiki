## Prerequisites
* Install the nx-cli globally `npm install -g nx`.
* Install the [nx console](https://marketplace.visualstudio.com/items?itemName=nrwl.angular-console) for vs-code.
* You have a .npmrc file located in your used file with the following:
```
//npm.pkg.github.com/:_authToken=${YOUR_TOKEN}
@workboard:registry=https://npm.pkg.github.com
```

* From the project root run `npm i` This will install all dependencies for all applications.
* Create a `.env.local` file under `apps/homepage-app` withe the following values:
```
NX_HOMEPAGE_API_PROXY_URL='http://local.myworkboard.com/wb/vnext/homepage/api/'
```

## Running the application

Run `nx serve homepage-app` to start the app locally on http://localhost:4200/. The app will automatically reload if you change any of the source files.

Run `nx serve homepage-api` to start the api locally on http://localhost:3333/. The app will automatically reload if you change any of the source files.

Run `nx run-many --target=serve --projects=homepage-app,homepage-api` to run both applications

## Build

Run `nx build my-app` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.

## Running unit tests

Run `nx test my-app` to execute the unit tests via [Jest](https://jestjs.io).

Run `nx affected:test` to execute the unit tests affected by a change.

## Running end-to-end tests

Run `nx e2e my-app` to execute the end-to-end tests via [Cypress](https://www.cypress.io).

Run `nx affected:e2e` to execute the end-to-end tests affected by a change.

## Using generators

run `nx g @nrwl/nest:module --help` to see available commands.
run `nx g @nrwl/nest:module my-module --dry run` to preview changes.

### Generate a new application

Run `nx g @nrwl/[nest, node, react]:app my-app` to generate an application.

### Generate a library

Run `nx g @nrwl/[node, react]:lib my-lib` to generate a library.

Libraries are shareable across libraries and applications. They can be imported from `@nx-homepage/mylib`.

### Code scaffolding

Run `nx g @nrwl/react:component my-component --project=ui` to generate a new component.

Run `nx g @nrwl/nest:module my-module --project=api --directory lib` to generate a new nest module.

## Understand your workspace

Run `nx graph` to see a diagram of the dependencies of your projects.