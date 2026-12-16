# Bandit Level 11 -> Level 12
**Objective:** Decode a file encoded in Rot13.

**Solution:**
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Key Takeaway:** Ability to decode Rot13 strings using a native Linux binary.
