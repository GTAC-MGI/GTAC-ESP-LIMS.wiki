- Use meaningful variable and function names
- Keep functions small
- Don't Repeat Yourself
- Use constants instead of magic numbers
- Use type hints
- Use a functional style / comprehensions h
- Use the appropriate data structure for the task - list, dict, set, tuple, namedtuple, set, enum, frozenset, typeddict, class, pydantic data class
- Ravioli code, not spaghetti code - 
- Avoid side-effects with functions, keep referential transparency in mind (same outputs for every input)
- Code should be self-documenting and intention-revealing - "Code is prose. And design decisions should be narrative."
- Program to an interface, not an implementation (hide implementation details behind a consistant API) 
- Use guard clauses https://github.com/Bogdanp/dramatiq/pull/470/commits/3a644c6a5b49a4724907befaadf469ea692b99ea
- Use unpacking 
- Object-oriented design should follow the SOLID principles - https://youtu.be/pTB30aXS77U?si=-77VJssLnfVUkzn:
	- Single-Responsibility Principle
	- Open-Closed Principle
	- Liskov Substitution Principle
	- Interface Segregation Principle
	- Dependency Inversion Principle

---

Helpful links
- https://github.com/zedr/clean-code-python
- https://towardsbettertech.substack.com/p/program-to-an-interface-not-an-implementation
- https://stackabuse.com/functional-programming-in-python/
- https://dev.to/delia/the-pasta-theory-of-programming-b90
- https://stackabuse.com/unpacking-in-python-beyond-parallel-assignment/
- https://refactoring.guru/