# FileSure CIN & LLPIN Checker

A clean, responsive, zero-dependency web app that validates Indian **Corporate Identity Numbers (CIN)** and **LLP Identification Numbers (LLPIN)** in bulk.

## Features
- Paste one or many CINs / LLPINs (one per line)
- Validates every segment of a 21-character CIN:
  - Listing status (`L` = Listed, `U` = Unlisted)
  - 5-digit NIC industry code
  - 2-letter Indian State / UT code
  - 4-digit year of incorporation (1850 to current year)
  - 3-letter company type (`PTC`, `PLC`, `OPC`, `GOI`, `SGC`, `NPL`, `FTC`, etc.)
  - 6-digit ROC registration number
- Validates LLPIN format (`AAA-1234`) and flags missing hyphens
- Clear error breakdown explaining *exactly* what is wrong with invalid IDs
- Summary stats bar, filter tabs (All / Valid / Invalid / Companies / LLPs), live search, and **Export CSV**
- Mobile-responsive layout (table on desktop, stacked cards on mobile)
- Built-in **Load sample list** button with tricky test cases

## Run locally
Open `index.html` directly in any browser — no build step required.

## Deploy for free
- **GitHub Pages:** Push these files to a public GitHub repo, go to *Settings → Pages*, select `main` branch and `/ (root)`.
- **Netlify / Vercel:** Drag and drop this folder or connect the GitHub repo directly.
