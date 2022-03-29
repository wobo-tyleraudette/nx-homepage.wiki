## What is it?
* Nx is a build system with first class monorepo support and powerful integrations.
* Nx can be as simple, or as extensible as we want it to be

_I wan't to note that this will not be a "true" mono repo, but rather a shared repository between our front and back end. That we can easily expand on going forward._ 

**Companies that currently use mono repos**: Facebook, google, Uber, twitter, netflix.

## Code Consistency & Standards
* Generators create consistent code across applications
* Mono-repo structure allows easy sharing of code, including between front and back end
* Single set of dependencies (one package.json file)
* [Enterprise Standards](https://nx.dev/guides/monorepo-nx-enterprise)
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

## Github Actions
* Easily split code and implement [custom github actions](https://nx.dev/ci/monorepo-ci-github-actions)

## Downsides 
* Can be difficult to implement unsupported tech
* Short learning curve for devs
* Counter intuitive architecture 
* More complex ci/cd
* further reading 
  * [pains & gains](https://fyodor.io/nx-based-monorepo-pains-and-gains/)
  * [why you should switch from lerna to Nx](https://blog.nrwl.io/lerna-yarn-nx-faster-build-times-better-dev-ergonomics-2ec28463d3a5)
  * [Nx books](https://connect.nrwl.io/app/books) (requires free sign up)

## Outstanding Questions:
* [NX Cloud](https://nx.app/?utm_source=nx.dev&__hstc=221401095.b2e554c4e365b2751d2040d4941f926f.1645202594091.1647895159590.1647962548501.30&__hssc=221401095.1.1647962548501&__hsfp=4200062774)
  *  **What is it?** _Nx caches the output of any previously run command such as testing and building, so it can replay the cached results instead of rerunning it. Nx Cloud allows you to share the computation cache across everyone in your team and CI._
  * **Why use it?** [detailed description](https://blog.nrwl.io/introducing-nx-cloud-2-0-f1e5c2002a65)
  * The main reason to use nx cloud is to speed up build and test processes in our pipelines and git repos.
  * Flat pricing is available, as well as data limits for predictable pricing.
  * There are 3 versions of nx cloud:
    1. Nx Cloud
        * free for up to 500 hours saved per month
        * $1 per additional hour
    2. NX Private Cloud
        * docker image that can be deployed to your cloud - rather than hosted by Nx
        * $1 per hour saved
    2. NX Enterprise
        * docker image that can be deployed to your cloud - rather than hosted by Nx
        * No external api calls
        * Support, consulting, and other tools
        * Price tbd
* **Personal Recommendation:** Nx cloud is not necessary for small to mid size projects. If we get to a point with 10+ applications in our monorepo we _might_ want to implement it.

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
