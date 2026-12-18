Bandit Level 12 -> Level 13
Objective
The password for the next level is stored in data.txt, which is a hexdump of a file that has been repeatedly compressed.
Key Concepts & Commands
/tmp workspace: Home directories on Bandit are read-only, so working on a copy inside a unique directory under /tmp is required.
xxd -r: Reverses a hexdump back into its original binary form.
file: Inspects magic bytes (file headers) to identify the true format regardless of file extension.
Compression & archive tools: gzip -d, bzip2 -d, and tar -xf.
Walkthrough
1. Create a working directory and copy the file
mkdir /tmp/blasterinside
cd /tmp/blasterinside
cp ~/data.txt .
2. Revert the hexdump to binary
xxd -r data.txt > data.bin
file data.bin
3. Iteratively identify and decompress each layer
Repeat file -> rename if needed -> decompress until the output is ASCII text:
gzip: rename to .gz, then run gzip -d <file>.gz
bzip2: run bzip2 -d <file> (outputs <file>.out if no .bz2 extension is present)
tar: run tar -xf <file>
After peeling back all layers, the final file is plain ASCII text containing the password for bandit13.
4. Read the password & clean up
cat <final_file>
cd ~
rm -rf /tmp/blasterinside
Takeaways
Never rely on file extensions—use file to inspect actual file signatures (1f 8b for gzip, BZh for bzip2, ustar for tar).
Always clean up temporary files created in shared directories like /tmp.
Note: The actual password has been redacted.
Vérification : tape cat level12-13.md et assure-toi que la toute dernière ligne affichée est *Note: The actual password has been redacted.*.
