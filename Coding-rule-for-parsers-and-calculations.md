Here I (A. Togo) write suggestions of coding rules that are not covered by python lint.

## Use protected instance variables (`self._myvariable`)

Normally parsers and calculations should be able to be written straightforwardly from top to bottom in one simple flow. Each step in the flow can be well independent. If this is not the case, probably the data structure is not well designed.

Use of protected instance variables may not be very pythonic, but the code, especially parsers and calculations, can be huge to permit generality, and so for joint development, this makes us easy to trace the codes that are written by other people.

Instance variables in class starts with underscore, e.g., `self._myvariable`. When we need to access this variable from outside of the class, we create the getter and setter by the decorators (`@property`, `@myvariable.setter`).

## Do not do many jobs in `__init__` of classes

In `__init__` method, we try to keep doing minimum definitions. If we need to do some involved work in `__init__`, we can create another method such as `setup(self, ...)` and call it.

## Do not use meta-programing techniques

Meta programing techniques are useful when we want to implement the code before knowing what we want to implement exactly. But when the code grows, it makes very hard for newly coming developers to read and understand the written code. In principle, parsers and calculators should be able to be written straightforwardly. So we can avoid the meta-programing techniques as much as possible.