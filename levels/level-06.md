# Bandit Level 6 -> Level 7
**Objective:** Find a file on the server owned by user `bandit7`, group `bandit6`, and 33 bytes in size.
**Execution:**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```
**Key Takeaway:** Redirecting `stderr` (`2>/dev/null`) silences Permission denied errors when searching from root.
