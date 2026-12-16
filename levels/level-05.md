# Bandit Level 5 -> Level 6
**Objective:** Find a file inside `inhere` matching specific criteria (human-readable, 1033 bytes, not executable).
**Execution:**
```bash
find inhere/ -type f -size 1033c ! -executable -exec file {} +
cat inhere/maybehere07/.file2
```
**Key Takeaway:** `find` allows precise recursive filtering using file size (`c` for bytes) and negated permissions.
