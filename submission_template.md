# AI Code Review Assignment (Python)

## Candidate
- Name:
- Approximate time spent:

---

# Task 1 — Average Order Value

## 1) Code Review Findings
### Critical bugs
1. Incorrect divisor

The function divides by count = len(orders), which includes cancelled orders. This produces an incorrect average because cancelled orders are excluded from the total but still included in the count.

2. Division by zero

If orders is empty, the function raises a ZeroDivisionError. If all orders are cancelled, total > 0 may be false but division still occurs.

### Edge cases & risks
- Empty order list ([])
- All orders cancelled
- Missing keys ("status" or "amount")
- Non-numeric "amount" values
- Unexpected status values (e.g., "Canceled", "CANCELLED", None)
- Negative order amounts (refunds?)


### Code quality / design issues
- No validation of input structure
- No documentation or type hints
- Logic tightly couples filtering and aggregation
- Variable naming (count) is misleading
- Silent failure risk due to unchecked data assumptions


## 2) Proposed Fixes / Improvements
### Summary of changes
- Count only non-cancelled orders
- Prevent division by zero
- Add defensive checks
- Improve clarity and robustness
- Preserve original intent and simplicity


### Corrected code
See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

 ### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

If testing this function, focus on the following scenarios:
1. Happy path
Mixed cancelled and non-cancelled orders
Ensures correct filtering and averaging

2. All orders cancelled
Verifies division-by-zero prevention

3. Empty list
Confirms graceful handling without exceptions

4. Invalid data
Missing keys
Non-numeric amounts
Unexpected status values

5. Boundary values
Very large amounts
Zero or negative amounts

These tests ensure correctness, safety and robustness in real-world usage.


## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation
- Factually incorrect (divides by total orders, not valid orders)
- Ignores edge cases (empty list, all cancelled)
- Overstates correctness
- Lacks clarity about assumptions and limitations

### Rewritten explanation
> This function computes the average order value by summing the amounts of all non-cancelled orders and dividing by the number of valid (non-cancelled) orders. It safely handles edge cases such as empty input or fully cancelled order lists by returning 0.0 and includes basic validation to prevent runtime errors from malformed data.

## 4) Final Judgment
-Decision: Request Changes
### Justification
The original implementation contains a logical bug that produces incorrect results. It is unsafe for common real-world inputs. The explanation is misleading and does not reflect actual behavior.

### Confidence & Unknowns
High confidence that the corrected version fixes all identified issues.
Unknowns depend on:
1. Expected behavior for refunds or negative amounts
2. Whether cancelled orders should ever affect averages
3. Whether strict validation or exceptions are preferred over silent handling
---

# Task 2 — Count Valid Emails

## 1) Code Review Findings
### Critical bugs
- No runtime-blocking bugs, but the logic is functionally incorrect if “valid email” is meant in the standard sense.

- Any string containing "@" (e.g., "@", "abc@", "@xyz", "abc@xyz") is counted as valid.

### Edge cases & risks
- Non-string inputs (e.g., None, integers) cause a TypeError
- Empty strings are incorrectly counted as invalid only by coincidence
- Multiple @ symbols ("a@@b.com") counted as valid
- Missing domain or local part not detected
- Leading/trailing spaces not handled
- Case where emails is empty or None 

### Code quality / design issues
- Overly simplistic validation logic
- No input validation or normalization
- Function name implies email validity but logic checks only one character
- No documentation or type hints
- Assumes all list items are strings

## 2) Proposed Fixes / Improvements
### Summary of changes
- Ensure input is a string
- Strip whitespace
- Enforce exactly one @
- Require non-empty local and domain parts
- Maintain simplicity (no heavy regex unless required)

### Corrected code
See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`. 


### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?
1. Valid emails
"user@example.com"
Confirms correct counting
2. Invalid formats
"@", "user@", "@domain.com"
Ensures proper validation
3. Multiple @ symbols
"a@@b.com"
Common real-world malformed input
4. Whitespace handling
" user@example.com "
Ensures normalization
5. Non-string values
None, 123, []
Prevents runtime crashes
6. Empty list
Ensures graceful behavior
## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation
- Incorrect claim: the function does not validate email addresses
- Ignores potential runtime errors
- Overstates robustness and correctness
- Fails to describe actual behavior

### Rewritten explanation
> This function counts email like strings in a list by identifying entries that contain exactly one @ symbol and have non-empty local and domain parts. It safely skips non-string values, trims whitespace and returns 0 for empty input, providing a basic but reliable form of email validation.
## 4) Final Judgment
1. Justification
- Original logic does not meet the implied requirement of counting valid email addresses
- Explanation is misleading and factually incorrect
- Function is unsafe for heterogeneous input
2. Confidence & Unknowns
- High confidence in the corrected solution for basic validation
Unknowns depend on:
- Whether RFC-compliant validation is required
- Whether subdomains, Unicode emails, or strict domain rules matter
- Performance requirements for large datasets
---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings
### Critical bugs
- 

### Edge cases & risks
- 

### Code quality / design issues
- 

## 2) Proposed Fixes / Improvements
### Summary of changes
- 

### Corrected code
See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?


## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average

### Issues in original explanation
- 

### Rewritten explanation
- 

## 4) Final Judgment
- Decision: Approve / Request Changes / Reject
- Justification:
- Confidence & unknowns:
