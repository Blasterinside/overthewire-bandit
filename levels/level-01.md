# Bandit Level 1 -> Level 2
**Objective:** Read a file named `-` (dashed filename).
**Execution:**
```bash
cat ./-
```
**Key Takeaway:** Leading dashes are interpreted as command options; prefixing with `./` forces the shell to treat it as a file path.
