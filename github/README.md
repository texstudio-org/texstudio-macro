# TeXstudio–Maxima Macros

Documentation of the `Maxima`, `MaximaPlot` and `Latex-Maxima` scripts and of the quick-insert macros.

Author: Michel Gosse – michel.gosse@free.fr — December 2026

## Table of contents

1. [Overview](#1-overview)
2. [Requirements and installation](#2-requirements-and-installation)
3. [Maxima macro](#3-maxima-macro)
4. [MaximaPlot macro](#4-maximaplot-macro)
5. [Latex-Maxima macro](#5-latex-maxima-macro)
6. [Quick-insert macros](#6-quick-insert-macros)

## 1. Overview

This set of macros connects the TeXstudio editor to the Maxima computer algebra system. It consists of three scripts and a series of abbreviation macros (quick insertion of templates for the most common functions).

- **Maxima**: replaces a selected Maxima command with its result in LaTeX format.
- **MaximaPlot**: replaces a Maxima graphics command (`plot2d`, `draw2d`, `plot3d`…) with a PNG image and the corresponding `\includegraphics` command. The original command is kept as a comment so that it can be edited later.
- **Latex-Maxima**: from a selected LaTeX formula, appends the `=` sign followed by the result computed by Maxima, in LaTeX format. The original formula is kept.
- **Quick-insert macros**: abbreviations (`\mxexpand`, `\mxdraw2d`…) offered by TeXstudio's completion, which insert a Maxima command template to be filled in.

## 2. Requirements and installation

### 2.1 Requirements

- TeXstudio (using the latest versions is recommended). It can be downloaded at <https://www.texstudio.org/>.
- Maxima, installed and executable. The Linux scripts use the path `/usr/bin/maxima` by default (which can be changed in the script's configuration variables). The Windows scripts use `maxima.bat` by default, which assumes that Maxima is in the Windows path. Otherwise, the path to the Maxima binary can be set in the script (the path must be written between quotation marks).
- For **MaximaPlot**: Gnuplot, used by Maxima to produce the PNG images. This software is installed by default with Maxima.
- The document must be *saved* before using MaximaPlot, because the images are written in the folder of the `.tex` file.
- In the preamble: `\usepackage{graphicx}` for images, and `amsmath` for formulas.

### 2.2 Importing the macros

Download the file containing the macros from the website <https://maxima-french-doc.fr/interfaces/#macros-maxima-pour-texstudio> (Interfaces section). After unzipping, you will find:

- in the folder `macros-linux-fr`, the macros for Linux in French
- in the folder `macros-linux-eng`, the macros for Linux in English
- in the folder `macros-windows-fr`, the macros for Windows in French
- in the folder `macros-windows-eng`, the macros for Windows in English

The macros are provided in TeXstudio export files (`.txsMacro`). To install them:

1. Open **Macros > Edit Macros…**.
2. Use the import button and select the `.txsMacro` file.
3. Check that the **Maxima**, **MaximaPlot** and **Latex-Maxima** scripts appear in the list.

Each folder contains the 3 Maxima macros and the 21 shortcut macros for the templates of common commands. Only the Maxima macros are required. The other macros are optional.

### 2.3 Defining keyboard shortcuts

The shortcut entered in a macro's edit window is not always taken into account. It must be defined in **Options > Configure TeXstudio > Shortcuts**, by searching for the macro name.

## 3. Maxima macro

### 3.1 Principle

Select a Maxima command in the editor, then run the macro (**Macros** menu or shortcut). The command is evaluated by Maxima, the result is converted to LaTeX by Maxima's `tex` function and replaces the selection.

Example: select `integrate(x^2*sin(x), x)` then run the macro.

### 3.2 Options

One or more options may precede the command, separated from it by a space.

| Option | Effect |
|--------|--------|
| `@i` | result in inline math mode (`$...$`) |
| `@d` | result in display mode (`\[ ... \]`) |
| `@r` | raw LaTeX code, without delimiters (default behavior) |
| `@k` | keeps the original command as a comment above the result |

Example: `@d @k factor(x^4-1)` produces a comment line `% maxima : factor(x^4-1)` followed by the formula in display mode.

### 3.3 Maxima context

The context contains the definitions, `load(...)`, declarations or assumptions needed for the calculations of a document. It is placed in the document itself, between two marker lines:

```latex
%MAXIMA-CONTEXT
% A : matrix([1,2],[3,4])$
% f(x) := x^2 + 1$
% assume(a > 0)$
%END-MAXIMA-CONTEXT
```

The `%` character at the beginning of a line is removed before the text is sent to Maxima. Each line ends with `$` or `;`. An optional global context file can be specified in the `GLOBAL_CTX` variable (absolute path of a `.mac` file): it is loaded before the document's context.

You can define as many `MAXIMA-CONTEXT` blocks as you wish in a document, and place them anywhere in the document. These blocks are read in document order, so a new definition overrides the previous one if the chosen name is the same.

### 3.4 Error handling

The script first checks that parentheses and brackets are balanced. If Maxima returns an error (malformed command, context error, interactive question), a message is displayed and the document is *not* modified. An interactive Maxima question (for example about the sign of a variable) is resolved by adding `assume` or `declare` to the context.

### 3.5 Configuration variables

These variables are found in the 3 Maxima scripts:

| Variable | Role |
|----------|------|
| `MAXIMA` | path of the Maxima executable |
| `TMP` | temporary file sent to Maxima |
| `GLOBAL_CTX` | global context file (optional) |
| `DEFAULT_MODE` | default output mode: raw, `inline` or `display` |
| `KEEP_DEFAULT` | always keeps the command as a comment if `true` |
| `TIMEOUT` | maximum execution time, in seconds |

## 4. MaximaPlot macro

### 4.1 Principle

Select a Maxima graphics command then run the macro. The script adds the PNG options to the command, has Maxima run it, and replaces the selection with:

```latex
% MXPLOT fig_001.png
% plot2d(sin(x), [x,0,2*%pi])
\includegraphics[scale=1]{fig_001.png}
```

The first line records the image name, the second keeps the original command, the third inserts the image. The scale is set to 1 in the script. This value can of course be changed in the script. Otherwise, the user adjusts it afterwards in the document.

### 4.2 Recognized commands

`plot2d`, `plot3d`, `implicit_plot`, `contour_plot`, `draw2d`, `draw3d` and `draw`. The wxMaxima variants (`wxplot2d`, `wxdraw2d`, `wxdraw3d`…) are accepted: the `wx` prefix is removed before calling Maxima.

For commands of the `plot` family, the script adds the option `[png_file, "path"]`. For the `draw` family, it adds `terminal = 'png` and `file_name = "path"`, and automatically loads the `draw` package.

### 4.3 Image names and location

Images are saved in the *folder of the `.tex` file*. They are named `fig_001.png`, `fig_002.png`, etc. The script picks the first free number by searching both the folder and the document text: images belonging to another document in the same folder are therefore not overwritten.

### 4.4 Modifying a graphic

A graphic is rarely right on the first attempt. To modify it:

1. edit the command in the commented line;
2. select the **three lines** of the block (marker, command, `\includegraphics`);
3. run the macro again.

The script recognizes the `% MXPLOT` marker, reuses the same image name and overwrites it: no additional file is created. If only the first two lines are selected, the old `\includegraphics` line remains and appears twice.

### 4.5 Context and errors

The `%MAXIMA-CONTEXT` block is also used by MaximaPlot (defined functions, constants, etc.). In case of a Maxima error, or if the PNG is not created, a message is displayed and the text is not modified.

### 4.6 Configuration variables

| Variable | Role |
|----------|------|
| `MAXIMA`, `TMP`, `GLOBAL_CTX` | same as for the Maxima macro |
| `TIMEOUT` | maximum execution time (30 s by default) |
| `SCALE` | scale of `\includegraphics` (1 by default) |

## 5. Latex-Maxima macro

### 5.1 Principle

Select a formula written in LaTeX in the editor, then run the macro. The script:

1. appends the `=` sign after the formula;
2. converts the LaTeX formula into a Maxima command;
3. sends the command to Maxima, which evaluates it;
4. appends after the `=` sign the result, converted to LaTeX by Maxima's `tex` function.

Example: the selection `\frac{1}{2}+\frac13` becomes `\frac{1}{2}+\frac13 = \frac{5}{6}`.

If the selection is surrounded by math delimiters (`$...$`, `\(...\)`, `\[...\]` or `$$...$$`), they are kept and the `=` sign and the result are inserted *before* the closing delimiter, hence within the same formula. Spaces before and after the selection are preserved.

The conversion is a JavaScript port of wxMaxima's logic (the command "Paste LaTeX/MathML as Maxima code"). It works in two steps: reading the LaTeX as a layout tree (fractions, roots, superscripts, subscripts, delimiters, tables), then interpreting this tree to deduce the mathematical meaning (implicit multiplication, argument of a function without parentheses, `dx` ending an integral, etc.).

### 5.2 Recognized constructs

| LaTeX | Maxima command |
|-------|----------------|
| `\frac{a}{b}` | `a/b` (parentheses added only when necessary) |
| `x^2`, `x^{-1}` | `x^2`, `x^(-1)` |
| `\sqrt{x}`, `\sqrt[3]{x}` | `sqrt(x)`, `x^(1/3)` |
| `\sin x`, `\sin^2 x`, `\sin^{-1}(x)` | `sin(x)`, `sin(x)^2`, `asin(x)` |
| `\cos 2x` | `cos(2*x)` |
| `\ln`, `\log`, `\log_2 8` | `log`, `log`, `log(8)/log(2)` |
| `e^{x}`, `\pi`, `\infty` | `%e^x`, `%pi`, `inf` |
| `\int_0^1 x^2\,dx` | `integrate(x^2,x,0,1)` |
| `\int \frac{1}{x}\,dx` | `integrate(1/x,x)` |
| `\sum_{k=1}^{n} k^2` | `sum(k^2,k,1,n)` |
| `\prod_{i=1}^{5} i` | `product(i,i,1,5)` |
| `\lim_{x\to 0}\frac{\sin x}{x}` | `limit(sin(x)/x,x,0)` |
| `\lim_{x\to 0^+}\frac1x` | `limit(1/x,x,0,plus)` |
| `\frac{d}{dx} x^3` | `diff(x^3,x)` |
| `\frac{d^2 f}{dx^2}` | `diff(f,x,2)` |
| `\binom{n}{k}`, `n!` | `binomial(n,k)`, `n!` |
| `\begin{pmatrix}1&2\\3&4\end{pmatrix}` | `matrix([1,2],[3,4])` |
| `\left\|\begin{matrix}1&2\\3&4\end{matrix}\right\|` | `determinant(matrix([1,2],[3,4]))` |
| `x_1`, `x_{n+1}` | `x_1`, `x[n+1]` |
| `2x`, `2(x+1)`, `ab` | `2*x`, `2*(x+1)`, `a*b` |
| `\cdot`, `\times` | `*` |

The recognized matrix environments are `matrix`, `pmatrix`, `bmatrix`, `vmatrix` and `array`. Common functions (trigonometric and hyperbolic, `\exp`, `\ln`, `\log`, `\det`, `\max`, `\min`, `\gcd`, …) are recognized, as well as Greek letters.

### 5.3 Interpretation conventions

- **Implicit multiplication**: each letter is a separate variable. `ab` is read as `a*b`, and `2x` as `2*x`.
- **Constants**: `e` is read as `%e`. The letter `i` remains a variable; for the imaginary unit, write `\mathrm{i}`, which gives `%i`. Thus `e^{i\pi}` gives `%e^(i*%pi)` whereas `e^{\mathrm{i}\pi}` gives `%e^(%i*%pi)`.
- **Integrals**: the `d` followed by a variable ends the integral. The thin space `\,` before `dx` is ignored.
- **Derivatives**: `\frac{d}{dx}` followed by an expression, or `\frac{d^2 f}{dx^2}`, is read as a derivative via `diff`.
- **Sums and products**: the index must be of the form `k=1` and both bounds must be present.

### 5.4 Rejected cases

As in wxMaxima, anything that has no unique reading is rejected with an explanatory message, instead of producing a command that would mean something else: ± sign, ellipsis, text (other than simple words), unknown LaTeX command, unclosed parentheses or braces, overly nested formula (more than 100 levels). In this case, the document is not modified.

A selection containing several lines of calculation (for example an `align` environment with several lines) is also rejected: select a single formula.

### 5.5 Known limitations

- For matrices, `*` and `^` act *term by term* in Maxima. `\begin{pmatrix}1&2\\3&4\end{pmatrix}^2` therefore gives the matrix of squares, not the square of the matrix in the usual sense. The matrix product (Maxima's `.` operator) is not produced by the conversion.
- User-defined functions must be defined in the `%MAXIMA-CONTEXT` block, for example `f(x) := x^4$`.
- An interactive Maxima question (sign of a parameter) blocks the evaluation: add `assume` or `declare` to the context.

### 5.6 Context and configuration variables

The script uses the document's `%MAXIMA-CONTEXT` block and the optional global file `GLOBAL_CTX`, as the Maxima macro does. It adds `simpsum:true` at the beginning so that sums are evaluated.

| Variable | Role |
|----------|------|
| `MAXIMA` | path of the Maxima executable |
| `TMP` | temporary file sent to Maxima |
| `GLOBAL_CTX` | global context file (optional) |
| `TIMEOUT` | maximum execution time, in seconds |
| `SEP` | text inserted between the formula and the result (`" = "` by default) |

### 5.7 Examples to try

- `\frac{1}{2}+\frac13` gives $\frac{5}{6}$.
- `\int_0^1 x^2\,dx` gives $\frac{1}{3}$.
- `\sum_{k=1}^{n} k` gives Gauss's formula.
- `\frac{d}{dx} x^3` gives $3x^2$.
- `\left|\begin{matrix}1&2\\3&4\end{matrix}\right|` gives $-2$.

### 5.8 Origin and license

The converter is a JavaScript port of wxMaxima's LaTeX-to-Maxima conversion logic (file `src/MathImport.cpp`, Copyright © 2026 Gunter Königsmann, GPL license version 2 or later). This script is therefore distributed under **GPL-2.0 or later**, with wxMaxima credited as the source.

## 6. Quick-insert macros

### 6.1 How they work

These macros are of type *Normal*. Each macro has an *abbreviation* that starts with a backslash. Just type the first letters (for example `\mxe`), accept the completion suggestion, and the template is inserted.

The fields to fill in have the form `%<field%>`. Move to the next field with `Ctrl+Right`, and to the previous one with `Ctrl+Left`. The `Tab` key inserts a tab and is not used to move between fields. Once the template is filled in, select it and run the **Maxima** macro (or **MaximaPlot** for graphics templates).

**Important**: the macro name has no effect on completion; only the *Abbreviation* field is used, and it must start with a backslash.

### 6.2 Computer algebra

| Abbreviation | Template or Maxima function |
|--------------|-----------------------------|
| `\mxexpand` | `expand(%<expression%>)` |
| `\mxfactor` | `factor`, factorization |
| `\mxratsimp` | `ratsimp`, simplification of rational fractions |
| `\mxdiff` | `diff`, differentiation |
| `\mxint` | `integrate`, antiderivative |
| `\mxintd` | `integrate` with bounds, definite integral |
| `\mxlim` | `limit`, limit |
| `\mxsolve` | `solve`, solving an equation |
| `\mxsum` | `sum(%<f%>, %<k%>, %<a%>, %<b%>)` |
| `\mxtrigexp` | `trigexpand(%<expression%>)` |
| `\mxtrigred` | `trigreduce(%<expression%>)` |
| `\mxsolvesys` | `solve([%<eq1%>, %<eq2%>], [%<x%>, %<y%>])`, system |
| `\mxfindroot` | `find_root(%<f(x)%>, %<x%>, %<a%>, %<b%>)`, numerical solution of an equation |
| `\mxfloat` | `float(%<expression%>)`, approximate value |
| `\mxevnumber` | `ev(%<expression%>, numer)`, numerical evaluation |

### 6.3 Linear algebra

| Abbreviation | Template |
|--------------|----------|
| `\mxmatrix` | `matrix([%<a11%>, %<a12%>], [%<a21%>, %<a22%>])` |

To reuse a matrix `A`, define it in the `%MAXIMA-CONTEXT` block.

### 6.4 Lists

| Abbreviation | Template |
|--------------|----------|
| `\mxmakelist` | `makelist(%<expression in k%>, %<k%>, %<a%>, %<b%>)` |

### 6.5 Graphics templates

These templates insert a complete `draw2d` or `draw3d` command, with title, axes, color, line width, legend, etc. The "… frame" fields set the visible window of the graphic; the fields `a`, `b` (or `t1`, `t2`) set the interval over which the curve is drawn, which may be smaller than the frame.

| Abbreviation | Inserted template |
|--------------|-------------------|
| `\mxdraw2d` | curve $y=f(x)$ with `explicit(%<f(x)%>, x, %<a%>, %<b%>)` |
| `\mxdrawp2d` | plane parametric curve with `parametric(%<x(t)%>, %<y(t)%>, t, %<t1%>, %<t2%>)` |
| `\mxdraw3d` | surface $z=f(x,y)$ with `explicit(%<f(x,y)%>, x, %<a%>, %<b%>, y, %<c%>, %<d%>)`, viewing angle `view` and grid `xu_grid`, `yv_grid` |
| `\mxdrawp3d` | space parametric curve with `parametric(%<x(t)%>, %<y(t)%>, %<z(t)%>, t, %<t1%>, %<t2%>)` |

Example of the `\mxdraw2d` template once filled in, ready to be selected and processed by MaximaPlot:

```maxima
draw2d(
  title = "Courbes test",
  grid = true,
  xaxis = true,
  yaxis = true,
  xrange = [-5, 5],
  yrange = [-5, 5],
  color = blue,
  line_width = 2,
  key = "y=sin(x^2)",
  explicit(sin(x^2), x, -5, 5)
)
```
