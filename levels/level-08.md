# Bandit Level 8 -> Level 9
**Objective:** Find the only line of text that occurs only once in `data.txt`.
**Execution:**
```bash
sort data.txt | uniq -u
```
**Key Takeaway:** `uniq` only detects adjacent duplicate lines, so the input must be sorted first with `sort`.
