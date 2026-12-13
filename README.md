# NOLAN LEARNING CENTER — Upgrade

Modul interaktif NLC dalam format HTML + PDF (offline, tanpa CDN).

## Struktur
```
01_NAVAL_ARCHITECTURE/   — 16 modul kapal (fundamentals → CAD/FEA)
02_PROGRAMMING/          — 11 modul (Python, OOP, NumPy, Numerical)
03_ARTIFICIAL_INTELLIGENCE/ — 12 modul (AI → RAG → AI Tutor)
04_INTEGRATED_PROJECTS/  — 7 modul (capstone, engineering software)
```

## Fitur
- HTML interaktif: kuis + skor, flashcard, kalkulator rumus, diagram SVG
- Rumus: font Calibri (bukan monospace), LaTeX ter-render KaTeX
- Diagram: digambar dari angka di materi, disisipkan di subbab terkait
- PDF: via Edge headless + CDP (Chromium DevTools Protocol)
- Warna: navy #0b2a4a, biru #1673b8, oranye #f08a24
- Mobile-first: 390px aman

## Cara pakai
Buka file `.html` di browser. Mode gelap via tombol pojok kanan atas.
PDF tersedia untuk setiap file HTML.

## Build
- `project/modgen/modgen.py` — konverter MD → HTML
- `project/modgen/diag_all.py` — generator diagram SVG
- `project/cdp_pdf.js` — renderer PDF (Edge CDP)
