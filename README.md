# Modern LaTeX Diagram Templates

This repository provides a collection of modern, professional, and version-controllable LaTeX templates for generating architectural diagrams and technical presentation slides.

## Features

- **C4 Model**: Create System, Container, and Component diagrams with a modern Tailwind-inspired palette.
- **Sequence Diagrams**: Draw clean interaction flows with activation bars and easy-to-use macros.
- **UML Class Diagrams**: Professional UML 2.0 style class diagrams with multi-part nodes.
- **Beamer Slides**: Minimalist and modern presentation slides.

## 1. Getting Started

Before writing your LaTeX code, review the syntax rules, available macros, node styles, and code examples found in [diagram-templates.md](diagram-templates.md).

## 2. Using the Templates

1. Copy the required `.cls` and `.sty` files to your project directory.
2. Create a new `.tex` file. For standalone diagrams, it is recommended to use the `standalone` document class.
3. Import the required style package:
   - C4 Diagrams: `\usepackage{modern-c4-style}`
   - Sequence Diagrams: `\usepackage{modern-seq-style}`
   - UML Diagrams: `\usepackage{modern-uml-style}`
   - Presentation Slides: `\usepackage{modern-slide-style}`
4. Write your TikZ or Beamer code according to the templates provided.

## 3. Compilation

1. Compile the `.tex` document using `pdflatex`:
   ```bash
   pdflatex -interaction=nonstopmode your_document.tex
   ```
2. If the document includes complex references or table of contents, run the command twice.
3. The output will be a high-quality `.pdf` file.
