# pdfcrack

# PDF Password Recovery on Debian

This guide will help you recover your forgotten 8-character PDF password using your `100 words.txt` wordlist. Since you already have a wordlist, you can try that first before resorting to more time-consuming methods.

## Step 1: Install Required Tools

Open a terminal and install `pdfcrack` (the most straightforward tool for this task):

```bash
sudo apt update
sudo apt install pdfcrack
```

`pdfcrack` is specifically designed for PDF password recovery and is available in Debian's default repositories.

## Step 2: First Attempt - Use Your Wordlist

Since you already have a wordlist (`100 words.txt`), start with a dictionary attack. Navigate to the directory containing your PDF and wordlist, then run:

```bash
pdfcrack -f yourfile.pdf -w 100\ words.txt
```

Replace `yourfile.pdf` with the actual filename of your PDF.

**Why start here?** If your password is a common word or something you might have used before, this method will crack it within seconds. The `-w` option tells pdfcrack to use your wordlist as the password source.

## Step 3: Add Permutations to Wordlist Attack

If the direct wordlist fails, try adding simple permutations (like capitalizing the first letter):

```bash
pdfcrack -f yourfile.pdf -w 100\ words.txt -s
```

The `-s` flag attempts variations like changing the first character to uppercase. This is useful if your password might be a common word with slight modifications.

## Step 4: Brute Force Attack (Fallback Option)

Since you know the password is exactly 8 characters, you can brute force with a custom character set. This should be your last resort as it takes much longer:

```bash
pdfcrack -f yourfile.pdf -n 8 -m 8 -c abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789
```

This tells pdfcrack to:
- `-n 8` - Minimum password length 8 characters
- `-m 8` - Maximum password length 8 characters  
- `-c` - Character set to use (letters + numbers in this example)

**Important:** If you have any clues about the password (e.g., only lowercase letters, or letters+numbers only), you can narrow the character set to speed things up dramatically. For example, if it's only lowercase letters:

```bash
pdfcrack -f yourfile.pdf -n 8 -m 8 -c abcdefghijklmnopqrstuvwxyz
```

## Useful Tips

**Save and resume progress:** If you need to stop the cracking process, press `Ctrl+C`. pdfcrack automatically saves its progress to `savedstate.sav` in the current directory. To resume later:

```bash
pdfcrack -f yourfile.pdf -l savedstate.sav
```

This is extremely helpful for long brute-force sessions.

**Generate custom wordlists with Crunch:** If you know patterns in the password (e.g., "first 4 letters, last 4 numbers"), you can generate a targeted wordlist using `crunch`:

```bash
# Install crunch
sudo apt install crunch

# Example: 4 letters + 4 numbers pattern
crunch 8 8 abcdefghijklmnopqrstuvwxyz -t @@@@%%%% | pdfcrack -f yourfile.pdf -w /dev/stdin
```

This pipes the generated wordlist directly to pdfcrack without saving massive files to disk.

## What to Expect

- **Wordlist attack** with 100 words: Takes seconds to minutes
- **Wordlist + permutations**: Slightly longer, still fast
- **Brute force (8 chars, letters+numbers)**: ~62⁸ possibilities (218 trillion). This could take **days or weeks** depending on your computer's speed

## Alternative Tool: John the Ripper

If pdfcrack doesn't work, you can try John the Ripper. It uses a similar workflow:

```bash
# Install John
sudo apt install john

# Extract hash from PDF
pdf2john yourfile.pdf > pdf_hash.txt

# Crack with wordlist
john --wordlist=100\ words.txt pdf_hash.txt
```

The `pdf2john` tool extracts the password hash from your PDF so John can process it.

---

> **Important Note:** Use these techniques only for recovering access to PDF files you own or have explicit permission to test. Unauthorized access to encrypted documents is illegal in most jurisdictions.






# Wordlist Calculation: Pattern AAAA + Year (1950-2026)

## Your Password Pattern

```
[4 letters A-Z] + [4-digit year from 1950 to 2026]
Example: AAAA1950, HELL2024, XYZQ2000
```

## Total Possibilities Calculation

| Part | Formula | Result |
|------|---------|--------|
| First 4 characters (A-Z) | 26 × 26 × 26 × 26 | **456,976** combinations |
| Last 4 characters (years) | 2026 - 1950 + 1 = 77 years | **77** combinations |
| **TOTAL** | 456,976 × 77 | **35,187,152** |

**Approximately 35.2 million possible passwords.**

## Complete Lookup Table

| Year Range | Years Count | Total Words (× 456,976) |
|------------|-------------|-------------------------|
| 1950-1959 | 10 years | 4,569,760 |
| 1960-1969 | 10 years | 4,569,760 |
| 1970-1979 | 10 years | 4,569,760 |
| 1980-1989 | 10 years | 4,569,760 |
| 1990-1999 | 10 years | 4,569,760 |
| 2000-2009 | 10 years | 4,569,760 |
| 2010-2019 | 10 years | 4,569,760 |
| 2020-2026 | 7 years | 3,198,832 |
| **TOTAL** | **77 years** | **35,187,152** |

## Per-Letter Breakdown

| Letters (AAAA format) | Combinations | × 77 years = |
|----------------------|--------------|---------------|
| Each single letter (A-Z) | 26 × 26 × 26 × 26 = 456,976 | 35,187,152 |
| Per first letter (A???) | 26 × 26 × 26 = 17,576 | 1,353,352 |
| Per first two letters (AB??) | 26 × 26 = 676 | 52,052 |
| Per first three letters (ABC?) | 26 | 2,002 |
| Per exact prefix (ABCD) | 1 | 77 |

## File Size Estimation

| Storage Type | Size for 35M words |
|--------------|---------------------|
| Plain text (8 chars + newline = 9 bytes) | ~316 MB |
| Compressed (gzip) | ~30-40 MB |
| Without newlines (8 chars each) | ~281 MB |

## Time Estimation to Crack (With pdfcrack)

| Method | Speed (passwords/sec) | Time for 35M combos |
|--------|----------------------|---------------------|
| Old laptop | ~1,000 | ~9.7 hours |
| Average PC | ~5,000 | ~1.95 hours |
| Fast PC | ~15,000 | ~39 minutes |
| Very fast | ~30,000 | ~19.5 minutes |

**Note:** These are estimates. Actual speed depends on PDF encryption strength (AES vs RC4).

## How to Generate This Wordlist on Debian

### Method 1: Using Crunch (Recommended)

```bash
# Install crunch
sudo apt install crunch

# Generate pattern: 4 uppercase letters + 4 digits (years 1950-2026 only)
# But crunch can't easily filter year ranges. Better approach:
crunch 8 8 -f /usr/share/crunch/charset.lst ualpha -t @@@@%%%% | grep -E "[A-Z]{4}(195[0-9]|196[0-9]|197[0-9]|198[0-9]|199[0-9]|200[0-9]|201[0-9]|202[0-6])$" > wordlist.txt
```

### Method 2: Python Script (Cleaner, Faster Generation)

Save as `generate_wordlist.py`:

```python
import itertools

# Generate years from 1950 to 2026
years = [str(year) for year in range(1950, 2027)]

# Generate all 4-letter uppercase combinations
letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'

# Open output file
with open('wordlist.txt', 'w') as f:
    count = 0
    for combo in itertools.product(letters, repeat=4):
        prefix = ''.join(combo)
        for year in years:
            password = prefix + year
            f.write(password + '\n')
            count += 1
            if count % 100000 == 0:
                print(f"Generated {count} passwords...")
    
    print(f"DONE! Generated {count} passwords total (should be 35,187,152)")
```

Run it:

```bash
python3 generate_wordlist.py
```

### Method 3: Direct pdfcrack Without Generating Full Wordlist (BEST)

**You don't actually need to generate 35 million words!** Use pdfcrack with pattern matching:

```bash
# Install pdfcrack
sudo apt install pdfcrack

# Use crunch piped directly to pdfcrack (no intermediate file)
crunch 8 8 -f /usr/share/crunch/charset.lst ualpha -t @@@@%%%% | grep -E "[A-Z]{4}(195[0-9]|196[0-9]|197[0-9]|198[0-9]|199[0-9]|200[0-9]|201[0-9]|202[0-6])$" | pdfcrack -f yourfile.pdf -w /dev/stdin
```

This pipes the generated passwords directly to pdfcrack **without saving a 300+ MB file**.

### Method 4: Custom C Program (Fastest Generation)

If Python is too slow (35M passwords takes time), here's a C version:

```c
#include <stdio.h>

int main() {
    char letters[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    int years[77];
    
    // Fill years array
    for(int y = 0; y < 77; y++) {
        years[y] = 1950 + y;
    }
    
    // Generate all combinations
    for(int a = 0; a < 26; a++)
    for(int b = 0; b < 26; b++)
    for(int c = 0; c < 26; c++)
    for(int d = 0; d < 26; d++)
    for(int y = 0; y < 77; y++) {
        printf("%c%c%c%c%d\n", letters[a], letters[b], letters[c], letters[d], years[y]);
    }
    
    return 0;
}
```

Compile and run:

```bash
gcc -O3 generate.c -o generate
./generate > wordlist.txt
```

## Recommended Approach for Your Situation

Since you already have a 100-word wordlist and want to try this pattern:

```bash
# Don't generate all 35M if you're just testing!
# First try the most common years and letter patterns:

# Try only 4-letter common words + recent years
common_words="LOVE|HAPP|BEST|SUMM|WINT|SPRI|FALL|NICE|GREAT|COOL|WARM|HOME|WORK|CITY|LIFE|YEAR|DAY|NIGHT|MORN|EVEN|WORLD|HELL|HI"
for word in $(echo $common_words | tr '|' '\n'); do
    for year in {2018..2026}; do
        echo "${word}${year}"
    done
done > smart_wordlist.txt

pdfcrack -f yourfile.pdf -w smart_wordlist.txt
```

**Estimated time with smart filtering:** Under 1 minute.

## Summary Table

| Your Pattern | Total Possibilities | Disk Space | Crack Time (avg PC) |
|--------------|--------------------|------------|---------------------|
| AAAA + 1950-2026 | **35,187,152** | ~316 MB | ~2 hours |
| Common words (like LOVE, HELL, BEST) + recent years | ~200-500 | ~5 KB | seconds |

Start with the smart approach first (common 4-letter words). Only generate the full 35M list if that fails





# Explaining the pdfcrack Command Line

## The Full Command

```bash
pdfcrack -f yourfile.pdf -w 100\ words.txt -s
```

Let me break down each part:

| Part | Meaning |
|------|---------|
| `pdfcrack` | The program name |
| `-f yourfile.pdf` | **-f** = file → The PDF you want to crack |
| `-w 100\ words.txt` | **-w** = wordlist → Use this file as password list |
| `-s` | **-s** = smart permutations → Try word variations |

## Why `100\` with a Backslash?

The backslash (`\`) is **escaping the space** character.

- Your filename is `100 words.txt` (contains a space)
- Without the backslash, the terminal would think `100` and `words.txt` are TWO separate arguments
- The backslash tells Linux: "Treat this space as part of the filename, not a separator"

**Alternative ways to write the same thing:**

```bash
# Using quotes (easier to read)
pdfcrack -f yourfile.pdf -w "100 words.txt" -s

# Or rename your file to remove the space
mv "100 words.txt" 100_words.txt
pdfcrack -f yourfile.pdf -w 100_words.txt -s
```

## Why "100"? Is That Special?

**No, "100" is NOT special at all.** 

The number `100` just happens to be the name of your wordlist file. You said:

> "i have 100 worlds.txt"

So your file is literally named `100 words.txt` (probably containing 100 common passwords). The `100` is just the first part of the filename.

**Common naming patterns people use:**
- `100_words.txt` = 100 passwords
- `1000_passwords.txt` = 1000 passwords  
- `rockyou.txt` = 14 million passwords (famous wordlist)
- `common.txt` = common passwords

## What the `-s` Flag Actually Does

Without `-s`: pdfcrack tries each word EXACTLY as written

With `-s`: pdfcrack tries these **automatic variations** for each word:

| Original word | Variations tried |
|---------------|------------------|
| `password` | `Password`, `PASSWORD`, `passworD` |
| `cat` | `Cat`, `CAT`, `cAt` |
| `admin123` | `Admin123`, `ADMIN123`, `Admin123` |

So if your actual password is `Password` (capital P) but your wordlist has `password` (lowercase p), `-s` will still find it.

## Complete Example Workflow

Let's say your PDF is `secret.pdf` and your wordlist is `100 words.txt` containing:

```
password
admin
12345678
letmein
qwerty
...
```

```bash
# Correct command
pdfcrack -f secret.pdf -w "100 words.txt" -s

# What pdfcrack does internally:
# 1. Reads "password" from wordlist
# 2. Tries "password" on the PDF
# 3. Tries "Password"
# 4. Tries "PASSWORD"
# 5. Then moves to "admin", tries "admin", "Admin", "ADMIN"
# 6. And so on...
```

## If Your Wordlist Has NO Spaces

If you rename your file to remove the space (recommended):

```bash
# Rename first
mv "100 words.txt" wordlist.txt

# Then simply:
pdfcrack -f yourfile.pdf -w wordlist.txt -s
```

No backslash, no quotes needed.

## Summary

- `100` is **just a number in your filename** — nothing magical
- The backslash escapes the space character
- `-s` tries uppercase/lowercase variations of each word
- Your wordlist filename could be anything: `passwords.txt`, `mywords.txt`, `list.txt` — the tool doesn't care what it's named









### RESULT


### EAadhaar

```
when@master:~/Documents/PDF_HACK$ pdfcrack -f EAadhaar.pdf -w "words.txt" -s
PDF version 1.4
Security Handler: Standard
V: 2
R: 3
P: -4
Length: 128
Encrypted Metadata: True
FileID: 7e630cbcbdf5fef36b55f25e40f3b464
U: ffce2f02c1f7ef23072c15a0f08ba3b428bf4e5e4e758a4164004e56fffa0108
O: abb6db8d0ff7cedf3e09fd6ac1260d9fa775b2191233fa2e00be7070ca04649a
found user-password: 'BATH1980'

```



### TIME

```

pdfcrack -f EAadhaar.pdf -w "words.txt"



when@master:~/Documents/PDF_HACK$ file BATH_1980_EAadhaar__.pdf 
BATH_1980_EAadhaar__.pdf: PDF document, version 1.4, 1 page(s)



when@master:~/Documents/PDF_HACK$ time pdfcrack -f BATH_1980_EAadhaar__.pdf -w FULL_LIST.txt
PDF version 1.4
Security Handler: Standard
V: 2
R: 3
P: -4
Length: 128
Encrypted Metadata: True
FileID: 7e630cbcbdf5fef36b55f25e40f3b464
U: ffce2f02c1f7ef23072c15a0f08ba3b428bf4e5e4e758a4164004e56fffa0108
O: abb6db8d0ff7cedf3e09fd6ac1260d9fa775b2191233fa2e00be7070ca04649a
Average Speed: 44727.3 w/s. Current Word: 'AREV1987'
found user-password: 'BATH1980'

real    0m31.341s
user    0m31.120s
sys     0m0.064s


when@master:~/Documents/PDF_HACK$ cat FULL_LIST.txt | wc -l 
35187152

```



`qpdf` supports these encryption levels/options:

| Encryption  | Command Value     | PDF Version Support  | Security      |
| ----------- | ----------------- | -------------------- | ------------- |
| RC4 40-bit  | `40`              | Very old PDF readers | Very weak     |
| RC4 128-bit | `128`             | Old readers          | Weak/obsolete |
| AES 128-bit | `128 --use-aes=y` | Most modern readers  | Good          |
| AES 256-bit | `256`             | Modern PDF readers   | Strongest     |

Examples:

### 40-bit RC4

```bash
qpdf --encrypt pass pass 40 -- in.pdf out.pdf
```

### 128-bit RC4

```bash
qpdf --encrypt pass pass 128 --use-aes=n -- in.pdf out.pdf
```

### 128-bit AES

```bash
qpdf --encrypt pass pass 128 --use-aes=y -- in.pdf out.pdf
```

### 256-bit AES (recommended)

```bash
qpdf --encrypt pass pass 256 -- in.pdf out.pdf
```

---

## PDF reader support

### AES-256 (`256`)

Supported by:

* Adobe Acrobat 9+
* Adobe Reader modern versions
* Chrome PDF Viewer
* Firefox PDF Viewer
* Okular
* Evince
* Foxit Reader
* SumatraPDF
* Most Android/iPhone PDF apps

Some very old printers/scanners/PDF viewers may fail.

---

### AES-128

Very widely supported.

Good balance for compatibility.

---

### RC4 40/128

Supported almost everywhere, including very old systems.

But security is poor and not recommended today.

---

## Recommended

### Best security

```bash
qpdf --encrypt pass pass 256 -- in.pdf out.pdf
```

### Best compatibility

```bash
qpdf --encrypt pass pass 128 --use-aes=y -- in.pdf out.pdf
```

---

You can check encryption info:

```bash
qpdf --show-encryption file.pdf
```

Example output:

```text
R = 6
P = -4
User password = 
Encryption method: AESv3
```

`AESv3` usually means AES-256.





Use this command:

```bash id="gms3zj"
qpdf --show-encryption file.pdf
```

Example:

```bash id="ukq0lu"
qpdf --show-encryption mybook.pdf
```

---

If `qpdf` not installed:

```bash id="5lqvkr"
sudo apt install qpdf
```

---

Example outputs:

### AES-256

```text id="mmdx8d"
R = 6
P = -4
User password = yes
Encryption method: AESv3
```

Meaning:

* `AESv3` = AES-256
* `R = 6` = modern strong encryption

---

### AES-128

```text id="5xjv8e"
R = 4
Encryption method: AESv2
```

Meaning:

* `AESv2` = AES-128

---

### Old RC4 128-bit

```text id="mt4evv"
R = 3
Encryption method: RC4
```

---

### Not encrypted

```text id="0q3y8o"
File is not encrypted
```

---

Quick meaning table:

| Output          | Encryption         |
| --------------- | ------------------ |
| `AESv3`         | AES-256            |
| `AESv2`         | AES-128            |
| `RC4`           | Old RC4 encryption |
| `not encrypted` | No password        |

---

Another useful tool:

```bash id="p83b8u"
pdfinfo file.pdf
```

Example:

```text id="jlwm43"
Encrypted: yes (print:yes copy:no change:no)
```

Install:

```bash id="y9q7eh"
sudo apt install poppler-utils
```



Your PDF is encrypted with:

| Field                         | Meaning                     |
| ----------------------------- | --------------------------- |
| `R = 3`                       | Old PDF encryption revision |
| `RC4` style                   | Old 128-bit encryption      |
| `Incorrect password supplied` | PDF needs password          |
| `P = -4`                      | Permissions flags           |

`R = 3` usually means:

R = 3

→ RC4 128-bit encryption (older security).

So your PDF is **NOT AES-256**.
It uses an older encryption method commonly used in older scanners/software.

---

Interesting part:

```text id="95o2ca"
modify anything: allowed
```

This means permissions are open after password unlock.

---

You can verify deeper using:

```bash id="9qg0rf"
qpdf --password='YOURPASS' --show-encryption file.pdf
```

Example:

```bash id="33u9ri"
qpdf --password='1234' --show-encryption BATH_1980.pdf
```

Then it may show:

```text id="cc1ezd"
stream encryption method: RC4
string encryption method: RC4
file encryption method: RC4
```

---

If you want convert old RC4 PDF → modern AES-256:

```bash id="0v8v4d"
qpdf --password='OLDPASS' \
      --decrypt old.pdf temp.pdf

qpdf --encrypt NEWPASS NEWPASS 256 -- \
      temp.pdf new-secure.pdf
```

Now `new-secure.pdf` uses strong AES-256 encryption.







### MORE

```
https://github.com/vikySeeker/eaadhaar_password_cracker
```