# Calculator CI Project

## Project Description
This project is a simple calculator implemented using Python. It supports basic arithmetic operations and uses unit testing to verify the correctness of the functions.

## Features
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero handling

## Project Structure
```text
calculator-CI/
│
├── calculator.py
├── tests/
│   └── test_calculator.py
├── .github/
│   └── workflows/
│       └── ci.yml
└── .gitignore
```

## Testing
The project uses Python unittest to test all calculator operations.

Run tests using:

```bash
python -m unittest discover -s tests -v
```

## Continuous Integration
GitHub Actions automatically runs the unit tests whenever code is pushed to the master branch or a pull request is created.

## Test Results
All 5 unit tests passed successfully.
