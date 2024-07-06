# Base

Middlewares executes for every request.

# Example

Middleware MUST execute and return `call_next`.

```python
from meator.interfaces.handlers.request import IHandler
from meator.interfaces.middleware import IMiddleware


class SimpleMiddleware(IMiddleware):
    async def __call__(self, call_next: IHandler, request: Request):
        return await call_next(request)
```