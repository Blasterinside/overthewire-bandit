# Bandit Level 12 → Level 13

## Objective
The password for the next level is stored in `data.txt`, which is a **hexdump** of a file that has been repeatedly compressed.

## Key Concepts & Commands
* **`/tmp` workspace:** Home directories on Bandit are read-only, so working on a copy inside a unique directory under `/tmp` is required.
* **`xxd -r`:** Reverses a hexdump back into its original binary form.
* **`file`:** Inspects magic bytes (file headers) to identify the true format regardless of file extension.
* **Compression & archive tools:** `gzip -d`, `bzip2 -d`, and `tar -xf`.

## Walkthrough

### 1. Create a working directory and copy the file
```bash
mkdir /tmp/blasterinside
cd /tmp/blasterinside
cp ~/data.txt .