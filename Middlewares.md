# Base

Middlewares executes for every request.

# Example

Middleware MUST execute and return `self.call_next`.

Available two ways:

1. Manually write `return await self.call_next(request)`

```python
class SimpleMiddleware(Middleware):
    async def __call__(self, request: Request):
        return await self.call_next(request)
```

2. Call `await super().__call__(request)`

```python
class SimpleMiddleware(Middleware):
    async def __call__(self, request: Request):
        return await super().__call__(request)
```