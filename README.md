# LaTeX-Templates

A collection of elegant LaTeX templates with automation scripts to kickstart
your writing workflow.

Currently, this repository features a highly polished **Essay Template**
designed for:

- Philosophical essays
- Journals
- Thought pieces
- Long-form reflective writing
- Academic-style personal essays

The typography is inspired by classic print layouts and as such will provide you
with that old school nostalgic vibe.

---

## Repository Structure

```text
.
├── templates/
│   └── essay/
│       ├── template.tex
│       └── references.bib
│
├── scripts/
│   └── new-essay
│
└── README.md
```

---

## Requirements

To use these templates, you need:

- A LaTeX distribution
- `biber` for bibliography management
- Bash
- _(Optional but recommended)_ `latexmk`

---

## Linux Installation Guide

---

### Ubuntu / Debian / Linux Mint

Install the required packages:

```bash
sudo apt update

sudo apt install \
    texlive-latex-extra \
    texlive-fonts-recommended \
    texlive-fonts-extra \
    texlive-bibtex-extra \
    biber \
    latexmk
```

---

### Arch Linux / EndeavourOS / Manjaro

Install the required packages:

```bash
sudo pacman -Syu

sudo pacman -S \
    texlive-basic \
    texlive-latex \
    texlive-latexextra \
    texlive-fontsextra \
    texlive-bibtexextra \
    biber \
    texlive-meta
```

---

### Fedora

```bash
sudo dnf install \
    texlive-scheme-medium \
    texlive-collection-latexextra \
    texlive-collection-fontsextra \
    texlive-biber \
    latexmk
```

---

### openSUSE

```bash
sudo zypper install \
    texlive \
    texlive-latexextra \
    texlive-biblatex \
    biber \
    latexmk
```

---

## Recommended (Full Installation)

If you frequently use LaTeX or want to avoid missing-package errors entirely,
install the full TeX Live distribution.

This is highly recommended for:

- Academic writing
- Thesis work
- Scientific papers
- Frequent template experimentation
- Complex package ecosystems

> ⚠️ Note:
>
> Full TeX installations are very large (multiple GBs), but they eliminate
> nearly all missing-package issues.

---

### Ubuntu / Debian

```bash
sudo apt install texlive-full
```

---

### Arch Linux

```bash
sudo pacman -S texlive-full
```

---

## Installation & Setup

---

### 1. Clone the Repository

#### HTTPS

```bash
git clone https://github.com/BitwiseSang/LaTeX-Templates.git
cd LaTeX-Templates
```

#### SSH

```bash
git clone git@github.com:BitwiseSang/LaTeX-Templates.git
cd LaTeX-Templates
```

---

### 2. Set Up the Template Directory

The script expects templates inside:

```text
~/Templates/essay
```

Create the directory:

```bash
mkdir -p ~/Templates/essay
```

Copy the templates:

```bash
cp templates/essay/template.tex ~/Templates/essay/
cp templates/essay/references.bib ~/Templates/essay/
```

---

### 3. Install the Script

Make the script executable:

```bash
chmod +x scripts/new-essay
```

Install it globally:

```bash
sudo cp scripts/new-essay /usr/local/bin/new-essay
```

---

## Usage

Create a new essay project:

```bash
new-essay MyProjectName
```

This automatically:

1. Creates a project folder
2. Copies the template
3. Copies the bibliography file
4. Opens the project in your editor

---

## Compiling Documents

---

### Recommended Method (latexmk)

Compile with:

```bash
latexmk -pdf MyProjectName.tex
```

This automatically handles:

- Multiple LaTeX passes
- Bibliography generation
- References
- Table of contents
- Cross-references

---

### Continuous Preview Mode

Automatically rebuild on save:

```bash
latexmk -pvc -pdf MyProjectName.tex
```

---

### Manual Compilation

If needed:

```bash
pdflatex MyProjectName.tex
biber MyProjectName
pdflatex MyProjectName.tex
pdflatex MyProjectName.tex
```

---

## Recommended Editor Setup

---

### Neovim + VimTeX

Install:

```bash
sudo pacman -S zathura zathura-pdf-mupdf
```

Add VimTeX to your plugin manager:

```lua
{
    "lervag/vimtex",
    lazy = false,
}
```

Useful shortcuts:

| Command | Action           |
| ------- | ---------------- |
| `\ll`   | Compile          |
| `\lv`   | View PDF         |
| `\lk`   | Stop compilation |

---

### VS Code

Recommended extensions:

- LaTeX Workshop
- Error Lens

---

## Customization

---

### Changing the Default Editor

Open the script:

```bash
sudo nano /usr/local/bin/new-essay
```

Find:

```bash
EDITOR="nvim"
```

Change it to:

```bash
EDITOR="code"
```

or:

```bash
EDITOR="nano"
```

---

### Changing the Template Location

Modify:

```bash
TEMPLATE_PATH=
```

inside the script.

---

## Template Features

The included essay template supports:

- Elegant typography
- Humanities-style essays
- Bibliographies via BibLaTeX
- Pull quotes / sidenotes
- Minimalist headers
- Styled section formatting
- Beautiful print-oriented spacing

---

## Troubleshooting

---

### Missing `.sty` Files

Example:

```text
! LaTeX Error: File `xxx.sty' not found.
```

Install extra packages.

#### Arch Linux

```bash
sudo pacman -S texlive-latexextra texlive-fontsextra
```

#### Ubuntu/Debian

```bash
sudo apt install texlive-latex-extra texlive-fonts-extra
```

---

### Bibliography Not Showing

Make sure `biber` is installed:

```bash
biber --version
```

Then compile again.

---

### Check Installed Packages

Example:

```bash
kpsewhich ebgaramond.sty
```

If it returns a path, the package is installed correctly.

---

## 📄 License

MIT
