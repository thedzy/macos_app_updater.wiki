# 🌐 Code Style Guide for macos_app_updater

To maintain code quality, readability, and consistency, this project follows a standardized code style. Please adhere to the following guidelines when contributing code.

_...and yes, I am not the best at this..._

---

## 📝 General Guidelines
- Follow **PEP 8** (Python Enhancement Proposal 8) for general style and formatting.
- Use **snake_case** for variable and function names.
- Use **UPPER_CASE** for constants.
- Keep line length under **120 characters**.

---

## 📌 Type Hinting
- Always use **type hints** for function parameters and return types.

### ✅ Example:
```python
def add_numbers(a: int, b: int) -> int:
    c: int = 6
    return a + b + 6