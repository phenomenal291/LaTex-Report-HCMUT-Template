# Report LaTeX Template

## Structure
- `main.tex`: Entry point.
- `Setup/preamble.tex`: Packages, macros, and layout.
- `Frontmatter/titlepage.tex`: Title page design.
- `Chapters/`: Document content (split into separate `.tex` files).
- `Images/`: Graphics and logos.
- `build/`: Hidden folder for all auxiliary files and the final PDF.

## Installation (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install texlive-full latexmk
```

## Compilation
Use `latexmk` to build the project automatically:
```bash
latexmk -pdf -pvc main.tex
```
The output PDF will be located at: `build/main.pdf`.

## Migration Notes
- **Prerequisites:** Requires `texlive-full` and `latexmk`.
- **Editor:** Works best with VS Code (LaTeX Workshop) or any editor supporting `latexmk`.
- **Cleanup:** Run `latexmk -c` to clean auxiliary files inside the `build/` folder.
