# User Registration Validator

A simple Python project for validating user registration inputs such as names, email addresses, and passwords.

## What it does

- Validates that a name is a non-empty string with more than two characters
- Checks email format and allows common top-level domains
- Verifies password strength with a capital letter, a number, and a minimum length

## Files

- [python_functions.py](python_functions.py) — validation logic
- [notebook.ipynb](notebook.ipynb) — interactive notebook version of the project

## Example

```python
from python_functions import validate_name, validate_email, validate_password

print(validate_name("Ava"))      # True
print(validate_email("ava@example.com"))  # True
print(validate_password("Password1"))     # True
```

## Notes

This project is a small practice example and is ready to be shared as a personal GitHub repository.
