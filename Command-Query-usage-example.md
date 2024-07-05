# Base

Command and Query inherit same Dispatcher, so have similar syntax.

# Example

```python
from dataclasses import dataclass

from mediator.dispatchers import CommandDispatcherImpl
from mediator.entities import Command
from mediator.interfaces.handlers import ICommandHandler

@dataclass
class IntCommand(Command[int]):
    answer: int


class IntCommandHandler(ICommandHandler[IntCommand, int]):
    async def __call__(self, request: IntCommand) -> int:
        return request.answer

async def main():
    c = CommandDispatcherImpl()

    c.register(IntCommand, IntCommandHandler())

    await c.handle(IntCommand(1))
```