# Student Result Processing Module

This is my Week 6 practical project. It is a small Python program that validates a student's details and scores, works out the total, grade, grade point and GPA, and displays the result.

Name: Akpanebu Emaediong Ime
Registration number: 202400138

## Project files

- `main.py` - runs the program and prints the result
- `validation.py` - checks student details and scores
- `grading.py` - grade boundaries and grade calculation
- `result_module.py` - total score, result record and GPA
- `test_grading.py` - tests for the grading routines
- `test_result_module.py` - tests for the result and GPA routines
- `README.md` - this file

## Setup

1.Open Visual Studio Code.
2.Create a folder named Week6_Student_Result_System.
3.Open the folder in VS Code.
4.Open Terminal → New Terminal.
5.Check Python with: python --version



## Execution

Run the program from inside the project folder:


python main.py


If `python` does not work, try `python3 main.py` or `py main.py`.

Expected output:

STUDENT RESULT
Student Name: John
Registration Number: CSC/2026/001
Course Code: SWE 306
Total: 87
Grade: A
Grade Point: 5
GPA: 4.0


## Testing

Run all the automated tests from inside the project folder:

```bash
python -m unittest -v

```

Each test should show `ok`. At the end you should see:


Ran 15 tests

OK

If a test fails, read the message to see the expected and actual values, fix the problem, and run the tests again.

### Boundary-value analysis

| Input | Reason | Result |
|-------|--------|--------|
| -1 | Invalid, below minimum | `ValueError` |
| 0 | Valid minimum | F |
| 1 | Just above minimum | F |
| 99 | Just below maximum | A |
| 100 | Valid maximum | A |
| 101 | Invalid, above maximum | `ValueError` |
| 39 / 40 | F to E transition | F / E |
| 44 / 45 | E to D transition | E / D |
| 49 / 50 | D to C transition | D / C |
| 59 / 60 | C to B transition | C / B |
| 69 / 70 | B to A transition | B / A |

Grade and grade point for selected scores (actual output):


Score  Grade  Grade point
0      F      0
39     F      0
40     E      1
45     D      2
50     C      3
60     B      4
70     A      5
100    A      5




## 7. Error handling (validation) examples

Invalid input is rejected with a clear exception instead of giving a wrong result. Actual outputs:

| Input | Exception and message |
| Assignment score of 25 | `ValueError: Assignment must be between 0 and 20` |
| Empty student name | `ValueError: Student name is required` |
| Registration number `12345` (not text) | `TypeError: Registration number must be text` |
| Assignment score `"18"` (text) | `TypeError: Assignment must be numeric` |
| Total score of 101 | `ValueError: Total score must be between 0 and 100` |



## 8. Code review of the original routine

```python
def x(a, b, c, n):
    t = a + b + c
    if t >= 70:
        g = "A"
    elif t >= 60:
        g = "B"
    elif t >= 50:
        g = "C"
    else:
        g = "F"
    print(n, t, g)
    return t
```

| No. | Weakness | Why it is a problem |
|-----|----------|---------------------|
| 1 | Unclear routine and parameter names (`x`, `a`, `b`, `c`, `n`, `t`, `g`) | Hard to read and maintain |
| 2 | Calculation, grading and printing are combined | Low cohesion; one change can break another job |
| 3 | No validation of score ranges or data types | Accepts -50, 500 or text |
| 4 | Incomplete grading policy (no D or E grade) | A score of 47 wrongly gets F |
| 5 | Output printed inside the processing routine | Logic cannot be reused or tested easily |
| 6 | No documentation or explicit failure contract | Callers do not know valid inputs or errors |
| 7 | Responsibilities are hard to test | The grade is never returned, only printed |
| 8 | Grade boundaries are hard-coded in an if/elif chain | Policy cannot be changed in one place |


## 9. Refactoring

### Workflow followed

1. Ran the original routine and recorded its outputs.
2. Identified code smells and documented the intended behaviour.
3. Extracted one responsibility at a time (validation, grading, result building, display).
4. Renamed routines and variables to communicate intent.
5. Removed duplicated rules and centralised configuration (`GRADE_BOUNDARIES`, `_check_total`).
6. Ran the automated tests after each meaningful change.
7. Compared outputs to confirm behaviour was preserved.

### Before and after

| Aspect | Original | Refactored |
|--------|----------|------------|
| Names | `x, a, b, c, n, t, g` | `calculate_total_score`, `generate_result`, `assignment`, `test`, `examination` |
| Responsibilities | One routine does everything | Separate validation, grading, results and display |
| Validation | None | Type and range checks with `TypeError` / `ValueError` |
| Grading scale | A, B, C, F | A, B, C, D, E, F with grade points |
| Output | `print` inside the logic | Routines return data; only `main.py` prints |
| Configuration | Hard-coded | `GRADE_BOUNDARIES` in one place |
| Testing | Not testable | 15 automated tests |

### Behaviour comparison

| Scores (assignment, test, exam) | Original | Refactored |
|---------------------------------|----------|------------|
| 18, 17, 52 | 87, A | 87, A |
| 15, 15, 30 | 60, B | 60, B |
| 10, 10, 30 | 50, C | 50, C |
| 5, 5, 20 | 30, F | 30, F |
| 10, 10, 25 | 45, F | 45, D |

Behaviour is preserved wherever the original policy was correct. The last row is a deliberate correction: the original had no D or E grade (weakness 4).



