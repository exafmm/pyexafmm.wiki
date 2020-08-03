# Style

Largely PEP8 driven, with a preference for NumPy docstyle.

## Variables

Snake case.

## Import Style

The following import order is preferred

```python
import builtins

import third_party

import self_made
```

The following import style is preferred

```python
import foo


def func(*args, **kwargs):
    foo.bar(*args, **kwargs)
```

to this,

```python
from foo import bar

def func(*args, **kwargs):
    bar(*args, **kwargs)
```