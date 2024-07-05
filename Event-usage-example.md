# Example

```python
from dataclasses import dataclass

from mediator.entities import Event
from mediator.interfaces.handlers import IEventHandler
from mediator.observers import EventObserverImpl


@dataclass
class IntEvent(Event):
    answer: int


class IntEventHandler(IEventHandler[IntEvent]):
    async def __call__(self, request: IntEvent) -> None:
        return None


async def main():
    c = EventObserverImpl()

    c.register(IntEvent, [IntEventHandler()])

    await c.handle(IntEvent(1))

```