# Why PDFcrack Didn't Work and How to Fix It

## The Problem: "The specific version is not supported (Standard - 6)"

This error means your PDF is encrypted with **AES-256 (128-bit key length, Revision 6)**, which `pdfcrack` **does not support**.

### Quick Explanation of PDF Encryption Revisions:

| Revision | Encryption | Key Length | pdfcrack Support |
|----------|------------|------------|------------------|
| R2 | RC4 | 40-bit | ✅ Supported |
| R3 | RC4 | 128-bit | ✅ Supported |
| R4 | AES-128 | 128-bit | ✅ Supported |
| **R5** | AES-256 | 256-bit | ❌ NOT supported |
| **R6** | AES-256 | 256-bit | ❌ NOT supported |

Your PDF uses **R6 (Standard - 6)** - the most secure PDF encryption. The `pdfcrack` developer has stated the tool is in "**maintenance-mode**" and will **not** be updated to support newer PDF encryption.

---

## Why Your qpdf Command Failed Too

Your command:
```bash
qpdf --encrypt PASSWORD BATH 256 -- input.pdf output.pdf
```

This creates a **PDF with R6 encryption** (256-bit AES). When you run `pdfcrack` on such a file, you get the unsupported error.

### To Make pdfcrack Work (Not Recommended - Weak Security)

If you insist on using pdfcrack, you must use **weaker encryption**:

```bash
# Use 128-bit AES (R4) - supported by pdfcrack
qpdf --encrypt "PASSWORD" "OWNER" 128 --use-aes=y -- input.pdf output.pdf

# Or use 128-bit RC4 (R3) - also supported
qpdf --encrypt "PASSWORD" "OWNER" 128 -- input.pdf output.pdf

# Or use 40-bit (R2) - very weak, cracks instantly
qpdf --encrypt "PASSWORD" "OWNER" 40 -- input.pdf output.pdf
```

**But Warning**: These weaker encryptions are **insecure** and shouldn't be used for real protection.

---

## How to Crack Your R6 PDF (Correct Solutions)

### Solution 1: Use `hashcat` (Recommended)

`hashcat` fully supports R6 PDFs:

```bash
# Step 1: Extract the hash from your PDF
# Install pdf2john (comes with john)
sudo apt install john

# Extract hash
pdf2john.pl yourfile.pdf > pdf_hash.txt

# Or use pdf2john.py (if you have python)
git clone https://github.com/truongkma/pdf2john
cd pdf2john
python3 pdf2john.py ../yourfile.pdf > hash.txt

# Step 2: Crack with hashcat
# Install hashcat
sudo apt install hashcat

# Crack with your wordlist (mode 10700 = PDF 1.4-1.7 R6)
hashcat -m 10700 -a 0 pdf_hash.txt "Word_list.txt"

# Or brute force pattern: 4 letters + 4 digits (year)
hashcat -m 10700 -a 3 pdf_hash.txt ?u?u?u?u?d?d?d?d
```

### Solution 2: Use `pdfrip` (Modern Alternative)

A newer tool specifically designed for modern PDFs:

```bash
# Install pdfrip
cargo install pdfrip

# Crack with your wordlist
pdfrip -w "Word_list.txt" yourfile.pdf

# Or brute force with pattern: 4 letters + 4 digits
pdfrip -m "?u{4}?d{4}" yourfile.pdf
```

### Solution 3: Use `john` (John the Ripper)

```bash
# Install john with R6 support
sudo apt install john

# Extract hash and crack in one go
john --wordlist="Word_list.txt" yourfile.pdf

# Or with pattern
john --stdout --incremental:alpha --max-length=4 | \
     awk '{print $0"1950"}' | \
     john --stdin yourfile.pdf
```

---

## Pattern Attack for Your Specific Case (AAAA + Year)

Your password pattern is `[4 letters] + [year]`, example: `BATH1980`

### Using hashcat (Fastest):

```bash
# Pattern: ?u = uppercase letter, ?d = digit
hashcat -m 10700 -a 3 pdf_hash.txt ?u?u?u?u?d?d?d?d
```

But this tries ALL 8-digit combos (26^4 × 10^4 = 456 million). To limit to years 1950-2026:

```bash
# Use a mask file
echo "?u?u?u?u1950" > mask.txt
echo "?u?u?u?u1951" >> mask.txt
# ... up to 2026

# Or use a more efficient approach - generate years list:
for year in {1950..2026}; do
    echo "?u?u?u?u$year"
done > mask.txt

hashcat -m 10700 -a 3 pdf_hash.txt mask.txt
```

### Using a custom wordlist generator (Python):

```python
import itertools

years = [str(y) for y in range(1950, 2027)]
letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'

with open('pattern_wordlist.txt', 'w') as f:
    for combo in itertools.product(letters, repeat=4):
        prefix = ''.join(combo)
        for year in years:
            f.write(prefix + year + '\n')

# Then use with hashcat:
# hashcat -m 10700 -a 0 pdf_hash.txt pattern_wordlist.txt
```

---

## Speed Comparison for R6 PDF Cracking

| Tool | R6 Support | Speed (passwords/sec) | Time for 35M combos |
|------|------------|----------------------|---------------------|
| pdfcrack | ❌ No | N/A | N/A |
| hashcat (CPU) | ✅ Yes | ~1,000-3,000 | ~3-10 hours |
| hashcat (GPU) | ✅ Yes | ~50,000-200,000 | ~3-12 minutes |
| pdfrip | ✅ Yes | ~2,000-5,000 | ~2-5 hours |

**Important**: R6 uses key stretching (multiple SHA-256 rounds), making it **much slower** to crack than older formats. Using a GPU dramatically improves speed.

---

## Summary - What You Should Do

1. **Stop using pdfcrack** - it cannot crack your R6 PDF
2. **Use hashcat** with GPU for fastest results
3. **Your password `BATH1980`** is already found from one of the PDFs - use that password to decrypt the other
4. For future reference, if you create encrypted PDFs you might need to crack, use:
   ```bash
   qpdf --encrypt "PASSWORD" "OWNER" 128 --use-aes=y -- input.pdf output.pdf
   ```
   This creates R4 encryption (still supported by cracking tools)

