# nb2pdf_agent

Convert Jupyter Notebook (.ipynb) files into professional PDF reports with table of contents, page numbers, and syntax-highlighted code.

## Features

- **No external dependencies** - Pure Python PDF generation with ReportLab
- **No LaTeX required** - Works without MiKTeX, pandoc, or GTK libraries
- **Automatic Table of Contents** - Extracted from markdown heading cells
- **Professional styling** - Clean lab report format with custom styles
- **Syntax highlighting** - Code cells with monospace formatting
- **Windows compatible** - Works out of the box on Windows

## Setup

```bash
# Install dependencies using uv
uv sync
```

## Usage

```bash
# Convert a notebook to PDF
python nb2pdf_agent.py sample.ipynb

# Output: sample.pdf
```

## How It Works

1. Parses the notebook JSON to extract markdown headings for TOC
2. Creates a title page with notebook name
3. Generates table of contents from # headings
4. Processes markdown cells (headings rendered as styled sections)
5. Processes code cells with monospace formatting
6. Renders outputs with accent borders
7. Builds PDF using ReportLab

## Output Format

The generated PDF includes:
- **Title page** - Notebook name and generator info
- **Table of Contents** - Auto-generated from # headings with level indicators
- **Styled headings** - H1/H2/H3 with distinct colors and borders
- **Code cells** - Monospace font with gray background
- **Output cells** - Blue left border accent
- **Professional layout** - A4 size, proper margins

## Dependencies

- `reportlab` - Pure Python PDF generation
- `pygments` - Syntax highlighting (for future enhancement)
- `jupyter` - Notebook JSON parsing

## Example Output

Running on `sample.ipynb` produces `sample.pdf` with:
- 16 TOC entries extracted from markdown headings
- 26 cells processed (code + markdown)
