HERON derives its coding standards [from RAVEN](https://www.github.com/idaholab/raven/wiki/RAVEN-Software-Coding-Standard), with the following exceptions:
- Variables, methods, and functions should be named according to PEP8 standards. In particular, `under_score` style naming is encouraged.
- Class names shall continue to use `CamelBack` with the first letter capitalized.
- Compatibility with Python 2 is not maintained in HERON, so imports from `__future__` are not required.

All other code standards, documentation, and commentary shall be according to the RAVEN standards.