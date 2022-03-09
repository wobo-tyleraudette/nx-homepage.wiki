# Code Organization & Naming Conventions
## Apps and Libs
* Apps configure dependency injection and wire up libraries. They should not contain any components, services, or business logic.
* Libs contain services, components, modules, utilities, etc. They have well-defined public API.
* A typical Nx workspace has many more libs than apps, so pay especially careful attention to the organization of the libs directory.

## Scope (Where a library lives, who owns it)
* It's a good convention to put applications-specific libraries into the directory matching the application name. This provides enough organization for small to mid-size applications.
```
nx-homepage/
├── apps/
│   ├── api-nest/
│   ├── webapp-react/
│   └── webapp-react-e2e/
├── libs/
│   ├── api-nest/
│   │    ├── registration/
│   │    │   ├── feature-main/
│   │    │   ├── feature-login/
│   │    │   ├── ui-form/
│   │    │   └── utils-testing/
│   │    ├── search/
│   │    │   ├── feature-results/
│   │    │   └── utils-testing/
│   │    └── shared/
│   │        └── ui/
│   ├── webapp-react/
│   │    ├── registration/
│   │    │   ├── feature-main/
│   │    │   ├── feature-login/
│   │    │   ├── ui-form/
│   │    │   └── utils-testing/
|   └── shared/
│       ├── ui/
│       └── utils-testing/
├── tools/
├── nx.json
├── package.json
└── tsconfig.base.json
```