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

## Speeds Up Velocity
* Nx gives all the tools for devs to quickly contribute to any project
  * Generators
  * Auto generate test files (e2e & unit)
* Extremely quick process to get started
* Only rebuild & tests new code

## Azure Pipeline Integration

## Downsides 
* Can be difficult to implement unsupported tech
* Short learning curve for devs
* Counter intuitive architecture 