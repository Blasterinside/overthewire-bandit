# Bandit Level 2 -> Level 3
**Objective:** Read a file with spaces in its filename (`--spaces in this filename--`).
**Execution:**
```bash
cat -- "--spaces in this filename--"
```
**Key Takeaway:** `--` signals the end of command options, and quotes prevent word splitting on spaces.
