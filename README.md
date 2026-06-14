# Modern LaTeX Diagram Templates

This repository provides a collection of modern, professional, and version-controllable LaTeX templates for generating architectural diagrams and technical presentation slides.

## Features

- **C4 Model**: Create System, Container, and Component diagrams with a modern Tailwind-inspired palette.
- **Sequence Diagrams**: Draw clean interaction flows with activation bars and easy-to-use macros.
- **UML Class Diagrams**: Professional UML 2.0 style class diagrams with multi-part nodes.
- **Beamer Slides**: Minimalist and modern presentation slides.

## Example Output

### C4 Architecture Diagram
![C4 Diagram Preview](examples/c4-example.png)

### Sequence Diagram
![Sequence Diagram Preview](examples/sequence-example.png)

## Why Choose LaTeX over Auto-Generators?

While automated rendering tools are quick to set up, they often struggle with complex architectures, resulting in unpredictable layouts and messy, "spaghetti-like" line routing. By leveraging LaTeX's built-in **TikZ drawing engine**, you retain absolute control over your visual architecture. 

![Drawing Diagrame as Code](basic_layout.png)

Embracing this **"Docs-as-Code"** approach allows you to:
* **Master Precision Layouts:** Move beyond rigid auto-routing. Use intuitive macros to define relative positions (e.g., `[right=4cm of API]`) or absolute Cartesian coordinates `(x, y)` to achieve perfect symmetry and logical grouping.

![adjusting layout](adjust_layout.png)

* **Fine-Tune Typography:** Easily target and scale font sizes (e.g., `\small`, `\large`) for specific nodes, sub-labels, or relational arrows without breaking the overall diagram grid.

![control fonts](control_font_size.png)

* **Guarantee Consistency:** Track architectural iterations natively via Git. Your diagrams remain infinitely scalable, immune to pixelation, and perfectly aligned with your engineering team's CI/CD documentation pipelines.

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

## 4. Beginner's Guide: Compiling an Example

If you are new to LaTeX, follow these steps to compile the included examples (C4 or Sequence Diagram):

1.  **Open your Terminal** (or Command Prompt).
2.  **Navigate to the examples folder**:
    ```bash
    cd examples
    ```
3.  **Run the compilation command** for the example you want to build:
    - To build the C4 Architecture Diagram:
      ```bash
      pdflatex -interaction=nonstopmode c4-example.tex
      ```
    - To build the Sequence Diagram:
      ```bash
      pdflatex -interaction=nonstopmode sequence-example.tex
      ```
    - To view the Mermaid vs LaTeX layout comparison:
      ```bash
      pdflatex -interaction=nonstopmode layout-comparison.tex
      ```
    *(See `examples/layout-comparison.md` for a detailed explanation of why this project avoids algorithmic layouts like Mermaid).*
4.  **Check the output**:
    - Once the command finishes, look for the generated `.pdf` file in the same `examples` folder.
    - Open the generated PDF to see your architectural or sequence diagram!

## The Step by Step Guide


### Step 1: Understanding the Project Structure (The Big Three)
This project is built on three core files with clear responsibilities:

1. **`modern-c4.cls` (Document Class)**: Defines the base skeleton (e.g., A4 paper size, base font sizes, margins). Think of this as the HTML boilerplate.
2. **`modern-c4-style.sty` (Style Package)**: The absolute core! It defines all the **colors (Tailwind palette)** and **TikZ component aesthetics** (border thickness, box sizes, rounded corners). Think of this as your CSS stylesheet.
3. **`your-diagram.tex` (Source Code)**: Where you actually write your diagram content. You declare your nodes, write the text, and connect the arrows here.

### Step 2: Core Concepts of TikZ (Canvas and Coordinates)
We use a tool called `TikZ` to draw in LaTeX. Imagine it as an **infinite Cartesian coordinate system (grid)**:
* The center of the canvas is usually `(0,0)`.
* Moving right increases the X-axis; moving up increases the Y-axis (default unit is centimeters).
* **Nodes**: Represent the boxes, cylinders, or actors in your diagram.
* **Paths (Draw)**: Represent the connecting lines and arrows between nodes.

All drawing code must be wrapped in this environment:
```latex
\begin{tikzpicture}[auto, >=stealth]
    % Your drawing commands go here
\end{tikzpicture}

```

### Step 3: Customizing Colors and Fonts

Open `modern-c4-style.sty` to see how the overall color scheme is configured using Hex codes. This repository defaults to a premium **Tailwind CSS palette**:

```latex
% Tweak these HTML color codes to completely change your diagram's theme!
\definecolor{DocText}{HTML}{1F2937}       % Dark Gray/Slate for text
\definecolor{DocPrimary}{HTML}{2563EB}    % Vibrant Blue (Primary)
\definecolor{SystemBlue}{HTML}{3B82F6}    % System Core Blue
\definecolor{ExtSystemGray}{HTML}{94A3B8} % External System Gray
\definecolor{DbGreen}{HTML}{10B981}       % Database Emerald

```

**Font Control**: The templates auto-detect your LaTeX engine (LuaLaTeX / XeLaTeX / pdfLaTeX) and load clean, modern sans-serif fonts like `Inter` or `Helvetica` to ensure the text looks sharp and technical.

### Step 4: Decoding C4 Component Styles

We have encapsulated standard C4 Model specifications into easy-to-use TikZ styles. In your `.tex` file, simply apply these style names to draw the corresponding components:

| Style Name | Applies To | Visual Appearance |
| --- | --- | --- |
| `c4_person` | Users / Actors / Clients | Solid blue border, light blue background |
| `c4_system` | Internal Software Systems | Solid blue border, rounded corners, spacious interior |
| `c4_container` | Containers (Web, API, Mobile) | Dashed blue border, white background (indicating internal scope) |
| `c4_database` | Databases / Storage | Green 3D cylinder shape |
| `c4_external` | External Systems (3rd Party) | Solid gray border, gray text for visual distinction |

### Step 5: Layout Technique 1 — Absolute Positioning (Precise Control)

When you want total control over where every box sits on the canvas, use the `at (X, Y)` command.

**Syntax:**

```latex
\node[style_name] (unique_id) at (X, Y) {Display Text \\ \normalfont\scriptsize Sub-text};

```

**Example:**

```latex
% Draw a user at the origin (0,0)
\node[c4_person] (user) at (0, 0) {User / Client \\ \normalfont\scriptsize Triggers Task};

% Draw a core service 6cm to the right at (6,0)
\node[c4_system] (orchestrator) at (6, 0) {Orchestrator Service \\ \normalfont\scriptsize State Machine};

```

### Step 6: Layout Technique 2 — Relative Positioning (Fluid Iteration)

As your architecture grows, manually updating `at(X,Y)` coordinates becomes tedious. This project supports **Relative Positioning**, allowing you to declare components based on their proximity to others.

**Syntax:**

```latex
\node[style_name] (unique_id) [direction=distance of reference_id] {Display Text};

```

**Refactored Example (Converting Absolute to Relative):**

```latex
\node[c4_person] (user) {User / Client};
% Placed exactly 4cm to the right of 'user'
\node[c4_system] (orchestrator) [right=4cm of user] {Orchestrator Service};
% Placed exactly 2.5cm above 'orchestrator'
\node[c4_database] (checkpointer) [above=2.5cm of orchestrator] {Checkpointer};

```

*Benefit: If you shift the `user` node later, `orchestrator` and `checkpointer` will automatically follow along!*

### Step 7: Connecting the Dots (Lines and Arrows)

Use the `c4_rel` style to draw arrows between your defined nodes.

**1. Straight Lines**

```latex
\draw[c4_rel] (user) -- node[above] {(1) Submit Task} (orchestrator);

```

*(The `node[above]` places the label directly on top of the line. You can also use `below`, `left`, or `right`.)*

**2. Orthogonal Lines (Right-Angles)**
To prevent lines from diagonally slicing through your diagram, use `|-` (vertical then horizontal) or `-|` (horizontal then vertical).

```latex
\draw[c4_rel] (critique.south) |- node[below, near end] {(5) Fetch Patterns} (vectordb.east);

```

**3. Curved Lines (Bended Edges)**
If two nodes request and respond to each other, straight lines will overlap. Use `bend` to curve them beautifully.

```latex
\draw[c4_rel] (orchestrator.40) edge[bend left=8] node[above, sloped] {Request} (generator.160);

```

*(Pro-tip: The `sloped` parameter magically rotates your text label to perfectly match the angle of the curved line!)*

### Step 8: Precision Alignment with Anchors

Notice the numbers in `(orchestrator.40)`? Those are **Anchors**.
TikZ treats every node like a shape with precise docking points. You can route lines exactly where you want them:

* **Compass points:** `.north`, `.south`, `.east`, `.west`
* **Degree angles:** `.0` (right), `.90` (top), `.180` (left), `.270` (bottom).
* **Fine-tuning:** Using `.40` means drawing the arrow from the 40-degree mark of the box, cleanly separating it from other incoming lines.

### Step 9: Putting It All Together (Code Teardown)

Here is a minimal working example (MWE) based on the concepts above:

```latex
\documentclass[margin=20pt]{standalone} % standalone automatically crops the PDF to fit the diagram
\usepackage{modern-c4-style}            % Import the modern C4 styles

\begin{document}
\begin{tikzpicture}[auto, >=stealth]

    % --- 1. Declare Nodes ---
    \node[c4_person] (user) at (0, 0) {User / Client \\ \normalfont\scriptsize Triggers Task};
    \node[c4_system] (orchestrator) at (6, 0) {Orchestrator Service \\ \normalfont\scriptsize State Machine};
    \node[c4_database] (db) at (6, 4.5) {Database \\ \normalfont\scriptsize PostgreSQL};

    % --- 2. Draw Relationships ---
    \draw[c4_rel] (user) -- node[above] {(1) Submit} (orchestrator);
    \draw[c4_rel] (orchestrator.north) -- node[right] {Save State} (db.south);

\end{tikzpicture}
\end{document}

```

### Step 10: Compilation & Troubleshooting

**How to compile in the terminal?**
Navigate to the directory containing your `.tex` file and run:

```bash
pdflatex -interaction=nonstopmode your_document.tex

```

**Top 3 Common Beginner Errors:**

1. **Error: `Paragraph ended before \tikz@deftypepath was complete**`
* **Cause:** You forgot the semicolon `;` at the end of a TikZ command! **Every** `\node` and `\draw` statement must end with a `;`.


2. **Error: `Package tikz Error: I do not know what to do with the option**`
* **Cause:** A typo in the style name (e.g., typing `c4-system` instead of `c4_system`). Double-check spelling against the `.sty` file.


3. **Issue: Node text overflows and makes the box super wide.**
* **Cause:** LaTeX won't auto-wrap text inside these nodes by default. You must manually insert `\\` where you want line breaks to keep your component boxes looking perfectly proportioned.

