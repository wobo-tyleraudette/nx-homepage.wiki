## Multi vs Mono Repo for frontend and backend
* _I wan't to note that this will not be a "true" mono repo (at least to start), but rather a shared repository between our front and back end.  If we do decide to utilize [NX](https://nx.dev/) then we absolutely go the mono way. If not we can explore multi repo._

**Companies that currently use mono repos:** Facebook, google, Uber, twitter, netflix.

### Multi Repo
| Pros  | Cons |
| ------------- | ------------- |
| Separtion of concerns | No ability to share code without publishes packages  |
| Cleaner git logs  | Unable to complete "vertical slice" stories  |
### Mono Repo
| Pros  | Cons |
| ------------- | ------------- |
| **Shared code, specifically interfaces**  | More initial work |
| Code consistency (linting, packages, patterns, etc)  | Messier git logs - need to have a consistent naming convention  |
| Easily extendable | |
| Single set of dependencies| |
| Single git setup | |
| One set of pipeline configs | |
| Set up CI/CD once | |
| Easily complete & deliver "vertical" full stack stories"
| Shared docker configs| |
| Code visibility for entire team||