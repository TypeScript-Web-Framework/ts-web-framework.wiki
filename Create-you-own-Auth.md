```typescript
export class AuthController extends Controller {
    public before () {
        if (!this.hasHeader("x-auth-token")) {
            return this.httpBadRequest();
        }
    }
}
```


```typescript
@Api
export class MyApiController extends AuthController {
    @HttpGet("/users/:id")
    public get () {
        return this.httpOk();
    }
}
```