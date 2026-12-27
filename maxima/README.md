# Maxima macros for TeXstudio

Three script macros that connect the [TeXstudio](https://www.texstudio.org/) LaTeX editor to the [Maxima](https://maxima.sourceforge.io/) computer algebra system. Compute, convert and plot without leaving your document.

Each macro is a single file that works on **Windows, Linux and macOS** (the system and the Maxima executable are detected automatically).

| Macro | File | What it does |
|---|---|---|
| **Maxima** | `Maxima.txsMacro` | Replaces a selected Maxima command with its result in LaTeX. |
| **MaximaPlot** | `MaximaPlot.txsMacro` | Replaces a selected Maxima graphics command with a PNG image and an `\includegraphics` line. The command is kept as a comment so the figure can be regenerated. |
| **Latex-Maxima** | `Latex-Maxima.txsMacro` | Takes a selected LaTeX formula, evaluates it with Maxima, and appends ` = ` followed by the result in LaTeX. |

The plain JavaScript source of each macro is also provided (`maxima.js`, `maxima-plot.js`, `latex-maxima.js`).

## Requirements

- TeXstudio (script macros enabled, the default).
- Maxima installed. For plots, Maxima needs Gnuplot (included in the standard installers).
- macOS support has been written from the platform conventions but has had little testing; feedback is welcome.

## Installation

1. In TeXstudio, open `Macros > Edit Macros...`.
2. Click `Import` and choose a `.txsMacro` file. Repeat for each macro.
3. Optionally assign a keyboard shortcut in `Options > Configure TeXstudio > Shortcuts` (search for the macro name).

If the macros do not find Maxima, set the `MAXIMA` variable at the top of the script (see [Configuration](#configuration)).

## Usage

### Maxima

Select a Maxima command, run the macro, and the selection is replaced by its LaTeX result.

```
integrate(1/(x^2+1), x)      ->   \arctan x
```

Options can be written at the start of the selection:

| Option | Effect |
|---|---|
| `@r` | Raw LaTeX (default). |
| `@i` | Result inside `$ ... $`. |
| `@d` | Result inside `\[ ... \]`. |
| `@k` | Keep the command as a `% maxima : ...` comment above the result. |

Example: `@d @k factor(x^2-1)`.

### MaximaPlot

Select a graphics command (`plot2d`, `plot3d`, `draw2d`, `draw3d`, `draw`, `implicit_plot`, `contour_plot`; a `wx` prefix such as `wxdraw2d` is accepted) and run the macro. The document must be saved: images are stored next to the `.tex` file as `fig_001.png`, `fig_002.png`, and so on.

The selection is replaced by:

```
% MXPLOT fig_001.png
% plot2d(sin(x), [x, 0, 2*%pi])
\includegraphics[scale=1]{fig_001.png}
```

To change a figure, edit the commented command, select the three lines, and run the macro again: the same file name is reused. `\includegraphics` requires the `graphicx` package.

### Latex-Maxima

Select a formula, with or without delimiters (`$...$`, `\(...\)`, `\[...\]`, `$$...$$`), and run the macro. The formula is kept and ` = ` plus the result is appended.

```
$\int_0^1 x^2\,dx$        ->   $\int_0^1 x^2\,dx = \frac{1}{3}$
```

Recognised constructions include fractions, powers, roots, trigonometric and other functions, sums, products, limits, integrals (definite and indefinite), derivatives (`\frac{d}{dx}`, `\frac{d^2}{dx^2}`), matrices and determinants. If the formula cannot be converted unambiguously, the text is left unchanged and an error message is shown.

Conventions and caveats:

- `e` is read as Euler's number (`%e`). `i` stays an ordinary variable; use `\mathrm{i}` for the imaginary unit (`%i`).
- Write multi-digit exponents and subscripts with braces: `2^{10}`, `x_{10}`. As in LaTeX, `2^10` means `2^1` followed by `0`.
- In Maxima, `*` and `^` on matrices act element by element, not as matrix product and power.

## Document context

All three macros read a Maxima context from the document, so that assumptions and definitions are available to every computation:

```latex
%MAXIMA-CONTEXT
% assume(x > 0)$
% f(x) := x^2 + 1$
%END-MAXIMA-CONTEXT
```

- Each line between the markers is sent to Maxima; a leading `%` is removed.
- You can use several blocks anywhere in the document. They are concatenated in file order, and apply to the whole document regardless of the cursor position.
- An optional global file (`GLOBAL_CTX`) is read first, which is handy for definitions shared by all your documents.

## Configuration

Variables at the top of each script:

| Variable | Meaning | Default |
|---|---|---|
| `MAXIMA` | Full path of the Maxima executable; empty means auto-detect. | `""` |
| `GLOBAL_CTX` | Absolute path of a global `.mac` context file (use `/` as separator, also on Windows). | `""` |
| `TIMEOUT` | Time limit in seconds (Linux, and macOS if `gtimeout` is installed). | 10 (30 for MaximaPlot) |
| `DEFAULT_MODE`, `KEEP_DEFAULT` | Default output mode and comment behaviour (Maxima). | raw, `false` |
| `SCALE` | Scale used in `\includegraphics` (MaximaPlot). | `"1"` |
| `SEP` | Separator inserted before the result (Latex-Maxima). | `" = "` |

Auto-detection looks for Maxima in these places:

| System | Executable | Temporary files |
|---|---|---|
| Windows | `maxima.bat` (must be in the `PATH`) | `%TEMP%` |
| Linux | `/usr/bin`, `/usr/local/bin`, `/snap/bin`, `/opt/maxima/bin` | `/tmp` |
| macOS | `/opt/homebrew/bin`, `/usr/local/bin`, `/opt/local/bin`, `Maxima.app` | `/tmp` |

If none is found, the command `maxima` is tried.

## Limitations

- Maxima is run in batch mode. If it asks an interactive question (for example whether a symbol is positive), it can hang; add the needed `assume` or `declare` lines to the context. A time limit protects against this on Linux, and on macOS with `gtimeout` (`brew install coreutils`); on Windows there is none.
- **Maxima 5.49.0 on Windows:** `plot2d` and `plot3d` can fail with the Lisp error `The variable GNUPLOT-PREAMBLE is unbound` (Maxima bug #4843, fixed in later development versions). MaximaPlot then reports that the PNG file was not created. Use `draw2d` / `draw3d`, which work with the macro, or upgrade to Maxima 5.50.0 or later.
- Only one formula per run for Latex-Maxima; multi-line selections are refused.
- The macros are plain scripts and do not check the Maxima version. They were written for current Maxima releases.

## License and credits

The LaTeX-to-Maxima converter in `Latex-Maxima` is a JavaScript port of the logic of wxMaxima's `MathImport.cpp` (Copyright (C) 2026 Gunter Königsmann), released under the GNU General Public License, version 2 or later. The macros are therefore distributed under **GPL-2.0-or-later**. Keep this notice and the header of the scripts when redistributing.
