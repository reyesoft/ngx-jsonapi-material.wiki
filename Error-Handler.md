Follow this steps to use `JamErrorHandler` instead of Angular's defalut `ErrorHandler`.

1. Provide `JamErrorHandler` instead of Angular's default `ErrorHandler` in your `AppModule`:
```typescript
import { ErrorHandler } from '@angular/core';
import { JamErrorHandler } from 'ngx-jsonapi-material';
...
providers: [
    ...
    { provide: ErrorHandler, useClass: JamErrorHandler }
    ...
]
...
```

2. If you want to automatically show a logout dialog when back end requests authentication, assign a class with a `logout` method to JamErrorHandler's `globalStateService` property in your AppModule`s `constructor`:
```typescript
export class AppModule {
    public constructor(
        public logOutClass: LogOutClass,
        public jamErrorHandler: JamErrorHandler
    ) {
        (errorHandler as JamErrorHandler).globalStateService = logOutClass;
    }
}
```