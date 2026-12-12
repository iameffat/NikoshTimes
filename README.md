## Why NikoshTimes? (কেন এই ফন্ট?)

In Bangladesh government offices, universities, and corporate documentation, **Nikosh** is the official standard for Unicode Bangla and **Times New Roman** is the standard for English. However, original `Nikosh.ttf` bundles oversized DejaVu Serif glyphs for Latin characters, forcing writers to manually switch fonts every time an English word, memo number, date, or acronym appears inside a Bangla document.

**NikoshTimes** eliminates constant font switching by uniting:
- **100% untouched Nikosh Bangla** — all 99 Bangla Unicode characters, `০–৯`, `৳`, `।`, `॥`, `ZWJ`/`ZWNJ`, and all **884 Bengali ligatures/conjuncts** (`যুক্তবর্ণ`, `কার`, `ফলা`, `রেফ`) with original `GSUB`/`GPOS`/`GDEF` shaping preserved.
- **100% authentic Times New Roman English** — exact `1:1` point-size match (`UPM 2048 -> 1024`), original **GPOS + legacy `kern` kerning** (`AV`, `To`, `Wa`, `P.O.`), plus **19 office symbols** missing from original Nikosh (`—`, `•`, `← ↑ → ↓`, `−`, `fi`, `fl`, `₹`, etc.).

---

## Visual Preview (ভিজ্যুয়াল প্রিভিউ)

### Original Nikosh vs. NikoshTimes
![Original Nikosh vs NikoshTimes Comparison](images/preview.png)

### NikoshTimes (Default & OpenType `ss01`) vs. NikoshTimesBAN
![NikoshTimes vs NikoshTimesBAN Live DirectWrite Verification](images/preview_both_variants.png)

### Exhaustive Bangla & English Character Set Test
![Full Bangla and English Character Set Verification](images/full_charset_test.png)

---

## Two Variants Included (দুটি ফন্ট ভ্যারিয়েন্ট)

| Feature | Original `Nikosh` | Original `NikoshBAN` | **`NikoshTimes`** | **`NikoshTimesBAN`** |
| :--- | :---: | :---: | :---: | :---: |
| Bangla Script & Conjuncts (`যুক্তবর্ণ`) | Nikosh | Nikosh | **Nikosh (100%)** | **Nikosh (100%)** |
| English Letters (`A–Z`, `a–z`) | DejaVu Serif | DejaVu / Fallback | **Times New Roman** | **Times New Roman** |
| English Digits (`0–9`, English keyboard) | DejaVu Serif | Bangla `০–৯` | **Times New Roman** | **Bangla `০–৯` (Nikosh)** |
| Bangla Digits (`০–৯`, Avro/Bijoy Unicode) | Nikosh | Nikosh | **Nikosh** | **Nikosh** |
| MS Word Auto-Numbering / Page Numbers in Bangla | No | Yes | **Optional (`ss01`)** | **Yes (Automatic)** |
| Times New Roman Kerning (`AV`, `To`, `Wa`) | No | No | **Yes** | **Yes** |
| Office Symbols (`—`, `•`, `← ↑ → ↓`, `−`) | Missing | Missing | **Included** | **Included** |

### Which variant should you use?
- Use **`NikoshTimes`** when you want **both** Bangla digits (`০–৯` via Bangla keyboard) and English Times New Roman digits (`0–9` via English keyboard) in the same document.
- Use **`NikoshTimesBAN`** whenever you need **MS Word Auto-Numbered Lists (`১., ২., ৩.`)**, **Bangla Page Numbers**, **Footnotes**, or Bangla digits typed directly from an English keyboard—while still keeping all English letters (`A–Z, a–z`) in crisp **Times New Roman**!

---
