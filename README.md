# Age-Height Calculator

A beginner Python script that checks both height and age before deciding whether someone may ride the roller coaster.

## What it does

- **Inputs:** age and height, each as a whole number (height is intended in centimetres).
- **Logic:** both values are converted to `int`, then checked with a nested `if`:
  - height below 120: not allowed (the message printed is `Your age doesn't match`, although it is the height check that failed)
  - height 120 or more and age 18 or more: allowed
  - height 120 or more and age under 18: not allowed
- **Output:** a welcome line, then one of the three messages above.

Both limits are inclusive (height 120 and age 18 pass). Non-integer input raises a `ValueError`, since input is not validated.

## Concepts practised

- Reading user input with `input()`
- Type conversion with `int()`
- Comparison operators (`>=`)
- Nested `if` / `else` statements
- `print()` output

## How to run

Requires Python 3. The filename contains a space, so quote it:

```bash
python3 "Age-Height Roller Coaster.py"
```

## Example sessions

```text
Welcome to the mary-go-round
What is your age?25
What is your height?150
You may go the roller coaster
```

```text
Welcome to the mary-go-round
What is your age?15
What is your height?150
You may not go the roller coaster
```

```text
Welcome to the mary-go-round
What is your age?25
What is your height?110
Your age doesn't match
```

## Files

| File | Description |
| --- | --- |
| `Age-Height Roller Coaster.py` | The age and height check script |
| `README.md` | This file |

A beginner Python exercise in nested conditions, building on the single-check Roller Coaster script.

## Author

Anshuman Tewary · [GitHub](https://github.com/anshumantewary-pm) · [LinkedIn](https://www.linkedin.com/in/tewary-anshuman/)
