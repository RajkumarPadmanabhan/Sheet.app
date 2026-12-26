# Spreadsheet Maker

A single-page web app that turns your data into a spreadsheet. Edit cells, highlight them in different colors, and download the result as Excel or PDF. No build step and no server.

## Features

- Type directly into cells, or paste from Excel or Google Sheets
- Import `.csv`, `.tsv`, `.txt` and `.xlsx` files
- Highlight cells in yellow, green, blue, pink, orange or purple, and make them bold
- Add or delete rows and columns, with undo (up to 50 steps)
- See the sum of selected numbers
- Download as `.xlsx` or `.pdf`, keeping highlights and bold
- Autosave in the browser (`localStorage`)
- Light and dark mode

## Getting started

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

Open `spreadsheet-maker.html` in a modern browser. An internet connection is needed to load the libraries.

To run it on a local server instead (requires Python 3):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/spreadsheet-maker.html`.

## How to use

| Task | Action |
|---|---|
| Select several cells | Drag with a mouse, Shift+click, or turn on **Select range** (for touch screens) |
| Select a whole row or column | Click the row number or column letter |
| Highlight | Select cells, then click a color (✕ removes it) |
| Move up or down | Arrow keys or Enter |
| Start over | **New sheet** (Undo brings the old one back) |

## Built with

- HTML, CSS and plain JavaScript
- [ExcelJS](https://github.com/exceljs/exceljs) 4.4.0 for Excel import and export
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 and [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) 3.8.2 for PDF export

## Deploying with GitHub Pages

1. Rename `spreadsheet-maker.html` to `index.html`.
2. Push to GitHub.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, and select your branch and the root folder.

## Limitations

- Import reads only the first worksheet, and does not keep its colors or styles
- Formulas are not calculated
- PDF export may not display non-Latin scripts (such as Malayalam) correctly
- Data stays in one browser on one device
