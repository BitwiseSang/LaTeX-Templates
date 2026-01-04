# LaTeX-Templates

A collection of LaTeX templates with scripts to kickstart your journey in LaTeX.

Currently, this repository features a highly polished **"Architecture of Thought"** template—designed for philosophical essays, journals, and thought pieces—along with an automation script to instantly scaffold new projects.

## 📂 Contents

* **`templates/essay/`**: Contains the source LaTeX files and bibliography.
    * `template.tex`: The master LaTeX template (Garamond font, custom headers, sidenotes).
    * `references.bib`: A dummy bibliography file to prevent compilation errors.
* **`scripts/`**:
    * `new-essay`: A Bash script to generate a new project folder, copy templates, and open your editor.

## 🛠 Prerequisites

To use these templates and the script, you need a standard LaTeX environment:

* **LaTeX Distribution:** TeX Live (Linux), MacTeX (macOS), or MiKTeX (Windows).
* **Biber:** Required for the bibliography.
* **Bash:** The script runs in a bash terminal.

**Linux (Debian/Ubuntu/Mint):**
```bash
sudo apt update
sudo apt install texlive-latex-extra texlive-fonts-recommended texlive-bibtex-extra biber
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone git@github.com:BitwiseSang/LaTeX-Templates.git
cd LaTeX-Templates
```

### 2. Set up the Template Directory

The script defaults to looking for templates in `~/Templates/essay`. You can either change this in the script or create the directory:

```bash
# Create the storage directory
mkdir -p ~/Templates/essay

# Copy the template files into it
cp templates/essay/template.tex ~/Templates/essay/
cp templates/essay/references.bib ~/Templates/essay/

```

### 3. Install the Script

Make the script executable and move it to your path so you can run it from anywhere.

```bash
chmod +x scripts/new-essay
sudo cp scripts/new-essay /usr/local/bin/new-essay
```

## ⌨️ Usage

To start a new writing project, simply open your terminal and run:

```bash
new-essay MyProjectName
```

**What happens next?**

1. A folder named `MyProjectName` is created in your current directory.
2. `MyProjectName.tex` is created from the template.
3. `references.bib` is copied over.
4. The project is automatically opened in your default editor (default: Neovim).

## ⚙️ Customization

### Changing the Default Editor

The script is set to open **Neovim** by default. To change this to VS Code, Nano, or another editor:

1. Open the script: `sudo nano /usr/local/bin/new-essay`
2. Find the line:
```bash
EDITOR="nvim"

```
3. Change it to your preference (e.g., `EDITOR="code"` or `EDITOR="nano"`).

### Changing the Template Location

If you prefer to keep your templates elsewhere, edit the `TEMPLATE_PATH` variable at the top of the `new-essay` script.

## 📄 License

MIT

```

```
