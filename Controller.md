# Reserved Methods & Properties
## Request
### request.hasIn
```typescript
if (this.request.hasIn('content-type', 'header') {
    // ...
}
```
### request.getIn
```typescript
const contentType = this.request.getIn('content-type', 'header');
```
### request.setIn
```typescript
this.request.setIn('content-type', 'header', 'application/json; charset=utf8');
```
### request.bodyAsJson
```typescript
this.request.bodyAsJson();
```

## Response
### response.ok
```typescript
this.response.ok();
```
### response.badRequest
```typescript
this.response.badRequest();
```
### response.internalServerError
```typescript
this.response.internalServerError();
```
### response.noContent
```typescript
this.response.noContent();
```
### response.accepted
```typescript
this.response.accepted();
```
### response.notFound
```typescript
this.response.notFound();
```
### response.unauthorized
```typescript
this.response.unauthorized();
```
### response.forbidden
```typescript
this.response.forbidden();
```
### response.methodNotAllowed
```typescript
this.response.methodNotAllowed();
```
### response.redirect
```typescript
this.response.redirect();
```
