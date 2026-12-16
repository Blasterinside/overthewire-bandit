# Bandit Level 9 -> Level 10
**Objective:** Find a human-readable password in a binary file.
**Execution:**
```bash
strings data.txt | grep "=="
```
**Key Takeaway:** `grep` doesn't display binary file contents by default in order to protect the terminal.
