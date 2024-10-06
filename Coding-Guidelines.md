## Coding Guidelines

- how to name files and how to organize them
- code formatting rules
- coding rules
   - naming convention for variables, functions, classes, interfaces, and more
   - handling exceptions - don’t ignore exceptions
   - when to raise an exception
   - when to use logging?
   - use assertions?
   - use guard clauses instead of nested “if”?
- do you require type hints?
   - how much detail in type hints?
- how to check coding style?
   - For example, flake8, pylint, or ruff [code checking tools](https://cpske.github.io/ISP/code-quality/?authuser=1#style-checkers-and-static-analysis-tools)
   - Does the project have a config file to customize flake8 or pylint? (Google has one for pylint)
    use an code formatting tool to make it easy?
        [Black](https://github.com/psf/black) the most famous code formatter
        [Pyink](https://github.com/google/pyink) by Google
        IDE code formatting. This maybe the easiest and IDE’s have plugins.

- [Comments and comment style](https://cpske.github.io/ISP/code-quality/?authuser=1#documentation-in-code), especially method and class docstring comments.