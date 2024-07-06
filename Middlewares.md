# Base

Middlewares executes for every request.

# Example

Middleware MUST execute and return `call_next`.

```python
class SimpleMiddleware(IMiddleware):
    async def __call__(self, call_next: CallNextType, request: Request):
        return await call_next(request)
```