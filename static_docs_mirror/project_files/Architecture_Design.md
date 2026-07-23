<!-- Purpose: Module structure, data flows, and inter-module contracts. The authoritative reference Claude uses when writing code. -->

## Modules

### code_base/happy_birthday.py
Standalone utility module. Exposes `print_happy_birthday(name: str) -> None`, which prints an original birthday greeting for the given name. No external dependencies. Runnable directly via `__main__` (defaults to "friend").
