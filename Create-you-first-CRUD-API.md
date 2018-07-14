```typescript
@Api
export class IndexController extends Controller {

    @HttpPost("/user/:id")
    public create () {
        this.httpOk();
    }

    @HttpGet("/user/:id")
    public read () {
        this.httpOk();
    }

    @HttpPut("/user/:id")
    public update () {
        this.httpOk();
    }

    @HttpDelete("/user/:id")
    public delete () {
        this.httpOk();
    }
}
```