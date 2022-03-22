## Code Consistency & Standards
* Generators create consistent code across applications
* Mono-repo structure allows easy sharing of code, including between front and back end
* Single set of dependencies (one package.json file)
* Shared config throughout the entire project
  * eslint
  * prettier
  * tsconfigs
  * dockerfiles

## Package Publishing
* Nx allows supports [library publishing](https://nx.dev/structure/buildable-and-publishable-libraries) out of the box
  * Nx is similar to lerna in some ways - but is focused on applications, rather than packages, & gives us way more out of the box.

## Developer Velocity
* Nx gives all the tools for devs to quickly contribute to any project
  * Generators
  * Auto generate test files (e2e & unit)
* Extremely quick process to get started
* Only rebuild & tests new code

## Azure Pipeline Integration
* Out of the box [pipeline integration](https://nx.dev/ci/monorepo-ci-azure)
  * easily split applications & only rebuild affected code

## Downsides 
* Can be difficult to implement unsupported tech
* Short learning curve for devs
* Counter intuitive architecture 

_I wan't to note that this will not be a "true" mono repo (at least to start), but rather a shared repository between our front and back end._ 

**Companies that currently use mono repos**: Facebook, google, Uber, twitter, netflix.

## Other supported tech
* React
* StoryBook
* Jest
* Cypress
* Nest.js
* Express
* TypeScript
* VSCode
* GraphQL
* Socket.IO
