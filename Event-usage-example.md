# Example

```python
from dataclasses import dataclass

from meator.entities import Event
from meator.interfaces.handlers import IEventHandler
from meator.observers import EventObserverImpl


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