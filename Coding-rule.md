Here we write suggestions of coding rules that are not covered by python lint.

## Use private instance variables

This may not be very pythonic, but the code, especially parsers and calculations, can be involved and for joint development, this makes us easy to trace the codes that are written by other people.

Instance variables in class starts with underscore, e.g., `self._myvariable`. When we need to access this variable from outside of the class, we create the getter and setter by the decorators (`@property`, `@myvariable.setter`).