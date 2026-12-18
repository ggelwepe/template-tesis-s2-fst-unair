# Template Tesis S2 FST UNAIR

LaTeX template for writing a **Tesis (S2)** or **Usulan Penelitian (proposal)**
for Fakultas Sains dan Teknologi Universitas Airlangga. Typography, margins,
page numbering, and front-matter rules follow the *Panduan Penyusunan Naskah
Proposal Tesis dan Tesis S2 FST UNAIR (2024)*; the approval sheet and examiners
sheet follow the layout accepted by the FST UNAIR library. All labels are
**Indonesian**, and the chapters follow the standard framework
(BAB 1.1 Latar Belakang Penelitian … 1.5 Sistematika Penyusunan Tesis, etc.).

## What the template implements

| Guideline rule | Where |
|---|---|
| Body text: Times New Roman 12 pt, **2 (double) spacing**, justify | `lib/init_APA.tex` (`mathptmx`, `setspace`), main file (`doublespacing`) |
| Margins body: top 4 cm, left 4 cm (+1 cm binding), bottom 3 cm, right 3 cm | `geometry` in `lib/init_APA.tex` |
| Margins cover/approval pages: 3 cm all sides | `\newgeometry` in `lib/cover*.tex` |
| Cover: label (TESIS / USULAN PENELITIAN), title TNR **18 pt bold caps** (max 20–30 kata), logo **4–6 cm** (colored outer / grayscale inner) between title and name, name + `NIM.` (not bold), pyramid footer `PROGRAM STUDI / FAKULTAS / UNIVERSITAS AIRLANGGA / TAHUN` | `lib/cover.tex`, `lib/cover4.tex` (for an English cover variant use `\GelarAkademik` + `\InstitusiInggris`) |
| BAB title: caps, bold 14 pt, centered on new page, single spaced; sub-bab (1.1) bold title case; sub-sub-bab (1.1.1) **not bold** | `titlesec` in `lib/init_APA.tex` |
| Page numbers (Panduan 2024): front matter Roman bottom-center, counted from cover but hidden until KATA PENGANTAR; body Arabic top-right, chapter-opening pages bottom center; lampiran bottom center | `fancyhdr` styles `unairfront`/`unairisi`/`plain` in `lib/init_APA.tex` |
| No running footer (not required by the 2024 Panduan) | — |
| Abstract: identity line (`Name, year. Title. Tesis ini di bawah bimbingan: ...`) above bold `ABSTRAK`, single spacing, max 200 kata, `Kata kunci` 3–5 words below | `lib/identitasabstrak*.tex`, `ubah/abstrak*.tex` |
| Approval sheet: Judul/Mahasiswa/NIM block + TESIS INI TELAH DISETUJUI + Pembimbing Utama/Pendamping + Mengetahui: Koordinator Program Studi; plus LEMBAR PANITIA PENGUJI (`lib/penguji.tex`) fed by `\PengujiSatu…` and `\TanggalUjian` | `lib/pengesahan.tex`, `lib/penguji.tex` |
| Front matter order: sampul, judul, pengesahan, penguji, pernyataan, kata pengantar, abstrak, abstract, daftar isi, daftar tabel, daftar gambar, daftar singkatan, daftar lampiran (penguji + singkatan are accepted additions beyond the Panduan's required list) | `lib/TataLetak.tex` |
| Table caption above, figure caption below (**bold**), centered; numbering per chapter; lists order: Tabel then Gambar | `caption` setup in `lib/init_APA.tex`, `lib/TataLetak.tex` |
| Paragraph indent 1.5 cm (6 ketukan) | `lib/TataLetak.tex` |
| Daftar pustaka: APA style, title left-aligned, single spacing within entries | `apalike` + `natbib`, main file |
| UNAIR logo | `lib/LogoUNAIR.png` (color) and `lib/LogoUNAIR-gray.png`, sourced from Wikimedia Commons (File:Logo-Branding-UNAIR-biru.png) |

## Dependencies

A full TeX distribution is required (pdflatex, bibtex). Choose one:

**Windows (winget)** — MiKTeX, which auto-installs missing packages on first
compile (prompt set to *Install on the fly*):

```powershell
winget install --id MiKTeX.MiKTeX -e
```

**Windows (TinyTeX)** — lightweight; install, then add the packages this
template needs:

```powershell
iwr https://yihui.org/tinytex/install-bin-windows.ps1 | iex
tlmgr install collection-latex-extra collection-fontsrecommended collection-mathscience ncctools listings setspace
```

**macOS (Homebrew)** — TeX Live:

```bash
brew install --cask mactex-no-gui   # or mactex if you want the GUI tools
```

**macOS / Linux (TinyTeX)** — same installer, then the extra packages:

```bash
curl -sL https://yihui.org/tinytex/install-bin-unix.sh | sh
tlmgr install collection-latex-extra collection-fontsrecommended collection-mathscience ncctools listings setspace
```

**Ubuntu/Debian (TeX Live):**

```bash
sudo apt install texlive texlive-latex-extra texlive-science texlive-fonts-recommended texlive-bibtex-extra
```

> **Note:** the project ships its own [`indonesian.ldf`](indonesian.ldf) — if your
> distribution also provides `texlive-lang-indonesian`, delete the local copy.
> Times New Roman is provided via `mathptmx` (built into TeX Live/MiKTeX).

## Compile

The commands below are identical on **Linux, macOS, and Windows** — every TeX
distribution (TeX Live, MiKTeX, TinyTeX) puts `pdflatex` and `bibtex` on the
PATH. Run from the project root in any shell (on Windows, PowerShell or cmd;
the double-quoted file names work as-is):

```sh
pdflatex "Template Tesis S2 FST UNAIR.tex"
bibtex   "Template Tesis S2 FST UNAIR"
pdflatex "Template Tesis S2 FST UNAIR.tex"
pdflatex "Template Tesis S2 FST UNAIR.tex"
```

> **Windows tip (MiKTeX):** if a first compile fails on a missing package,
> set the package manager to *Install on the fly (always)* in the MiKTeX
> Console, or run `initexmf --set-config-value [MPM]OnFlyInstallation=always`.

Output: `Template Tesis S2 FST UNAIR.pdf`.

Two ready-made examples are included:
- `Template Tesis S2 FST UNAIR.pdf` — sample built with `\Tesis{...}` (includes PERNYATAAN ORISINALITAS)
- `Proposal Tesis S2 FST UNAIR.pdf` — same sources built with `\ProposalTesis`: cover says USULAN PENELITIAN, LEMBAR PENGESAHAN USULAN PENELITIAN + LEMBAR PANITIA PENILAI USULAN PENELITIAN, no originality statement, and **only BAB 1–3** (a proposal has no results/conclusions yet — BAB 4 and BAB 5 are wrapped in `\ifthenelse{\boolean{bThesis}}` in the main file)

To regenerate the proposal sample: change `\Tesis{...}` to `\ProposalTesis` in the main file and compile again (or compile a copy with a different `-jobname`).

Clean-up (safe to run anytime; the files are regenerated on the next compile).

Linux / macOS (bash or zsh — uses brace expansion):

```bash
rm -f "Template Tesis S2 FST UNAIR".{aux,bbl,blg,brf,lof,log,lot,loa,out,toc,idx,synctex.gz}
```

Windows (PowerShell — no brace expansion, so loop over the extensions):

```powershell
"aux,bbl,blg,brf,lof,log,lot,loa,out,toc,idx,synctex.gz".Split(",") |
    ForEach-Object { Remove-Item "Template Tesis S2 FST UNAIR.$_" -ErrorAction SilentlyContinue }
```

## Project structure

```
.
├── Template Tesis S2 FST UNAIR.tex    # Main file — edit your data here
├── indonesian.ldf                     # Local Babel language file (do not delete)
├── PANDUAN-PENULISAN-NASKAH-S2.pdf    # FST UNAIR guideline (reference only)
├── Template Tesis S2 FST UNAIR.pdf    # Sample output — Tesis mode
├── Proposal Tesis S2 FST UNAIR.pdf    # Sample output — Proposal mode
├── lib/                               # Template machinery
│   ├── init_APA.tex                   # Packages + page setup + commands
│   ├── TataLetak.tex                  # Front matter order & numbering
│   ├── cover.tex / cover4.tex         # Sampul luar / sampul dalam (halaman judul)
│   ├── pengesahan.tex                 # Lembar pengesahan (certificate layout)
│   ├── penguji.tex                    # Lembar Panitia Penguji (examiners sheet)
│   ├── identitasabstrak*.tex         # Identity block on abstract pages
│   ├── formatCV.tex                   # Lampiran/biodata wrapper
│   └── LogoUNAIR.png / LogoUNAIR-gray.png  # UNAIR logos (color / grayscale)
├── ubah/                              # Your content — edit these
│   ├── pengantar.tex / abstrak.tex / abstrakEng.tex
│   ├── nomenklatur.tex / DaftarRiwayatHidup.tex / pustaka.bib / Foto.jpg
└── bab1/ … bab5/                      # Chapters — edit the .tex, add images here
```

## How to use

1. **Main file** — set at the top of `Template Tesis S2 FST UNAIR.tex`:
   - Book type: `\Tesis{Magister Sains (M.Si)}` or `\ProposalTesis`
   - `\ProgramStudi{S2 Teknik Biomedis}` and `\Tahun{2025}` — printed on the cover
   - `\Judul{...}` (≤ 20 kata), `\JudulEng{...}`; `\JudulSingkat{...}` is optional (only used if you re-enable a running footer)
   - `\Mahasiswa{Nama}{NIM}` — name/NIM flow to cover, sheets, abstract, and PDF metadata
   - `\PembimbingSatu{...}{NIP}` (utama), `\PembimbingDua{...}{NIP}` (pendamping)
   - `\PengujiSatu…Empat{Nama}{NIP}` + `\TanggalUjian` — feed LEMBAR PANITIA PENGUJI
   - `\Fakultas{Fakultas Sains dan Teknologi}`, `\KaDep{...}{NIP}` = koordinator program studi
2. **Content** — replace placeholders in `ubah/` and `bab1/`–`bab5/`.
3. **Lampiran** — add extra lampiran after the CV with `\chapter{...}` (numbered
   `LAMPIRAN A/B/...`, bottom-center page numbers); for `\chapter*` add
   `\addcontentsline{loa}{chapter}{JUDUL}` so it appears in DAFTAR LAMPIRAN.
4. **References** — APA (`apalike`): `\citet` → Nama (tahun), `\citep` → (Nama, tahun).

## Known deviations / caveats

- The guideline states Bab numbering both as Arabic ("BAB 1", §6.C.2) and
  Roman in examples (Lampiran 6/9). This template follows the explicit rule:
  **BAB 1, 1.1, 1.1.1**. Change `\renewcommand{\thechapter}{\Roman{chapter}}`
  in `lib/init_APA.tex` if your study program requires Roman.
- `ubah/nomenklatur.tex` renders as **DAFTAR SINGKATAN** (an accepted addition
  beyond the 2024 Panduan's required list) and sits before DAFTAR LAMPIRAN;
  delete its `\input` in `lib/TataLetak.tex` if your study program does not
  want it.
- The hard-cover (Lampiran 3) requires a *colored embossed* logo — printed
  externally; the PDF cover uses the colored logo, the inner title page the
  grayscale one.
