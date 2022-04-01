## Modules
These application are built using [NestJS Modules](https://docs.nestjs.com/modules)
* Each app has a single `app.module.ts` file where it's dependencies are injected
* All other modules live under `libs/homepage-api/api` for external requests & `libs/homepage-api/data` for db queries.
* The @Module() decorator takes a single object { controllers, providers, imports, exports } whose properties describe the module.

### Example file structure
## App
```
📦homepage-api
 ┣ 📂src
 ┃ ┣ 📂app
 ┃ ┃ ┣ 📜app.controller.spec.ts
 ┃ ┃ ┣ 📜app.controller.ts
 ┃ ┃ ┣ 📜app.module.ts
 ┃ ┃ ┣ 📜app.service.spec.ts
 ┃ ┃ ┗ 📜app.service.ts
 ┃ ┣ 📂assets
 ┃ ┃ ┗ 📜.gitkeep
 ┃ ┣ 📂config
 ┃ ┃ ┣ 📜config.ts
 ┃ ┃ ┗ 📜secrets.service.ts
 ┃ ┗ 📜main.ts
```
## Libraries
```
📦libs
 ┣ 📂homepage-api
 ┃ ┣ 📂api
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂lib
 ┃ ┃ ┃ ┃ ┣ 📂user
 ┃ ┃ ┃ ┃ ┃ ┣ 📜index.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.controller.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.controller.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.module.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.spec.ts
 ┃ ┃ ┃ ┃ ┃ ┣ 📜user.service.ts
 ┃ ┃ ┃ ┃ ┃ ┗ 📜user.transform.ts
 ┃ ┃ ┃ ┗ 📜index.ts
```
### Controllers
* The entry point into the application, and define the api routes.
* Handle all logic behind validating requests & sending responses with correct codes.
* In order to keep controllers clean and readable use transform files when significant business logic is needed.
* Utilize [NestJS Decorators](https://docs.nestjs.com/custom-decorators)
```
import { Controller, Get } from '@nestjs/common';
import { UserService } from './user.service';

@Controller()
export class UserController {
  constructor(private userService: UserService) {}

  @Get('/user/userInfo/:id')
  getUserInfoObservable(@Param() params) {
    const { id } = params
    return this.userService.getUserInfo(id);
  }
}
```

### Providers (services):
* Services handle db queries and http requests, they return data or throw errors.
* They do not contain business logic. 
* HttpService will return an observable which is ingested by the controller.

This is an example service which makes an http call to get a fake name:
```
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { AxiosResponse } from 'axios';
import { map, Observable } from 'rxjs';

@Injectable()
export class UserService {
  constructor(private httpService: HttpService) {}

  getUserInfo(): Observable<AxiosResponse<string>> {
    return this.httpService
      .get('https://api.namefake.com')
      .pipe(map((res) => res.data));
  }
}
```

## Injection
```
******** User Module ********
@Module({
  imports: [HttpModule],
  controllers: [UserController],
  providers: [UserService],
})
export class UserModule {}

******** App Module ********
@Module({
  imports: [HttpModule, UserModule],
  exports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```



