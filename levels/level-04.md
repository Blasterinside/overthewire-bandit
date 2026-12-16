# Bandit Level 4 -> Level 5
**Objective:** Identify the only human-readable file among several files in `inhere`.
**Execution:**
```bash
cd inhere && file ./* && cat ./-file07
```
**Key Takeaway:** The `file` utility inspects file content to determine data types regardless of extensions.
