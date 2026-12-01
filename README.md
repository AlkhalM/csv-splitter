
# CSV Splitter

A browser-based tool for splitting large historical trading data CSV files.

Designed for files such as:

- XAUUSD M1
- BTCUSD M1
- EURUSD M1
- Other historical market data

## Features

- User-defined maximum output file size.
- Automatic calculation of the required number of files.
- Two-step preparation and export process.
- Automatic sequential filenames.
- Option to repeat the CSV heading row.
- User-selectable heading row number.
- Preserves original data bytes.
- Handles quoted fields and embedded line breaks.
- Maintains original record order.
- Creates individual CSV files.
- Creates a ZIP archive containing all output CSV files.
- Verifies part sizes and source record coverage.
- Processes data locally in the browser.

## Installation

1. Create a GitHub repository named `csv-splitter`.
2. Upload `index.html` and `README.md` to the root of the repository.
3. Open the repository's Settings.
4. Select Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Select the `main` branch.
7. Select `/(root)`.
8. Click Save.

GitHub Pages will publish the website.

## How to use

### Step 1: Prepare

1. Open the published website.
2. Select your original CSV file.
3. Enter the maximum output file size in MB.
4. Enable or disable the repeated-heading option.
5. Enter the heading row number if enabled.
6. Click Prepare split & show output information.

The website scans the CSV and displays:

- Original file size.
- Original record count.
- Number of required output files.
- Combined output size.
- Individual output file sizes.
- Size limit verification.

### Step 2: Export

1. Click Choose destination folder & export.
2. Select the destination folder.
3. The website creates a new output folder.
4. The folder contains all individual CSV parts and the ZIP archive.

## Heading row behaviour

The heading row is selected using a 1-based row number.

For example, if the original CSV is:

Date,Open,High,Low,Close
2026-01-01,100,102,99,101
2026-01-02,101,103,100,102

With heading repetition enabled and row number 1, each output part
will start with:

Date,Open,High,Low,Close

The original source records are retained. When a heading row other
than row 1 is selected, an additional copy is placed at the beginning
of each part, while its original occurrence is preserved.

## Output naming

Example:

BTCUSD_M1_part_01.csv
BTCUSD_M1_part_02.csv
BTCUSD_M1_part_03.csv
BTCUSD_M1_parts.zip

The original filename is used as the naming base.

## Privacy

CSV contents are processed locally in the browser.

The website does not upload the original CSV to GitHub or an application server.

The ZIP library is loaded from jsDelivr when exporting.

## Browser requirements

Use a recent desktop version of Google Chrome or Microsoft Edge.

The destination-folder selection uses the File System Access API.
It requires a secure HTTPS website, which GitHub Pages provides.

## Important

- MB uses decimal units: 1 MB = 1,000,000 bytes.
- The configured size includes the repeated heading row.
- Splitting occurs only between complete CSV records.
- Original CSV bytes are not decoded and re-encoded.
- If a selected heading is repeated, those added copies are intentional.
