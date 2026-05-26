You can password protect a PDF in Debian/Linux using `qpdf`.

First install:

```bash
sudo apt update
sudo apt install qpdf
```

Basic command:

```bash
qpdf --encrypt PASSWORD PASSWORD 256 -- input.pdf output.pdf
```

Example:

```bash
qpdf --encrypt mypass123 mypass123 256 -- book.pdf book-lock.pdf
```

* `book.pdf` → original file
* `book-lock.pdf` → password protected PDF
* `256` → strong AES-256 encryption

---

Ask password interactively (safer):

```bash
read -s -p "Enter PDF Password: " PASS
echo
qpdf --encrypt "$PASS" "$PASS" 256 -- input.pdf output.pdf
```

---

Batch function for current directory:

```bash
pdf_lock() {
    sudo apt install -y qpdf

    read -s -p "PDF Password: " PASS
    echo

    for f in *.pdf; do
        [ -f "$f" ] || continue

        base="${f%.pdf}"

        qpdf --encrypt "$PASS" "$PASS" 256 -- \
            "$f" "${base}-locked.pdf"

        echo "Locked: ${base}-locked.pdf"
    done
}
```

Use:

```bash
pdf_lock
```

It will create:

```text
book.pdf
book-locked.pdf
```

for all PDFs in current folder.







```


when@master:~/Documents/PDF_HACK$ crunch 8 8 -f /usr/share/crunch/charset.lst ualpha -t @@@@%%%% | grep -E "[A-Z]{4}(195[0-9]|196[0-9]|197[0-9]|198[0-9]|199[0-9]|200[0-9]|201[0-9]|202[0-6])$" >>FULL_LIST.txt
Crunch will now generate the following amount of data: 41127840000 bytes
39222 MB
38 GB
0 TB
0 PB
Crunch will now generate the following number of lines: 4569760000 
when@master:~/Documents/PDF_HACK$ 




when@master:~/Documents/PDF_HACK$ cat FULL_LIST.txt | head
AAAA1950
AAAA1951
AAAA1952
AAAA1953
AAAA1954
AAAA1955
AAAA1956
AAAA1957
AAAA1958
AAAA1959



when@master:~/Documents/PDF_HACK$ cat FULL_LIST.txt | wc -l
35187152
when@master:~/Documents/PDF_HACK$ 




when@master:~/Documents/PDF_HACK$ cat FULL_LIST.txt | tail
ZZZZ2017
ZZZZ2018
ZZZZ2019
ZZZZ2020
ZZZZ2021
ZZZZ2022
ZZZZ2023
ZZZZ2024
ZZZZ2025
ZZZZ2026





when@master:~/Documents/PDF_HACK$ ls -alh
total 303M
drwxrwxr-x  2 when when 4.0K May 26 14:41 .
drwxr-xr-x 15 when when 4.0K May 26 14:41 ..
-rw-rw-r--  1 when when 303M May 26 14:31 FULL_LIST.



```




