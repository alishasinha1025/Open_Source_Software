# VITyarthi — Open Source Software Case Study

## The Unravelling of Netscape: How Mozilla Was Born from Corporate Failure

A case study in open source governance, community trust, and the ethics of releasing what you cannot control.

**Course:** Open Source Software — NGMC  
**Type:** Individual Case Study  
**Submission Deadline:** 31st March, 2026  
**Max Marks:** 100

---

## Repository Contents

```
.
├── README.md                  ← You are here
├── casestudy.js               ← Node.js script that generates the Word document
└── CaseStudy_Mozilla.docx     ← The generated case study (Word format)
```

---

## What This Project Does

This repository contains a script that programmatically generates a fully formatted Word document (`.docx`) for a VITyarthi open source software case study assignment. The case study covers the Netscape → Mozilla → Firefox governance story as a lens for understanding open source ethics, corporate stewardship, and community trust.

The document includes:
- A formatted cover page
- Five substantive parts covering background, structural problems, the Mozilla Foundation, complications, and deeper questions
- A five-section student assignment (Sections A through E)
- An evaluation rubric table
- Clickable, underlined hyperlinks to all reference sources

---

## Prerequisites

Before running this project, make sure the following are installed on your machine:

### 1. Node.js (v16 or later)

Check if Node.js is installed:
```bash
node --version
```

If not installed, download it from the official site:  
👉 https://nodejs.org/en/download/

### 2. npm (comes bundled with Node.js)

Check if npm is available:
```bash
npm --version
```

---

## Environment Setup

### Step 1 — Clone or download the repository

If you have Git installed:
```bash
git clone https://github.com/your-username/vityarthi-casestudy.git
cd vityarthi-casestudy
```

Or download the ZIP from GitHub and extract it, then navigate to the folder:
```bash
cd vityarthi-casestudy
```

### Step 2 — Install the `docx` package globally

This project uses the [`docx`](https://www.npmjs.com/package/docx) npm package to generate Word documents programmatically.

Install it globally so Node.js can find it from any directory:
```bash
npm install -g docx
```

> **Note:** If you get a permissions error on macOS/Linux, prefix with `sudo`:
> ```bash
> sudo npm install -g docx
> ```

Verify the installation:
```bash
npm list -g docx
```

You should see output like:
```
/usr/local/lib
└── docx@9.x.x
```

---

## Running the Project

### Step 3 — Generate the Word document

From inside the project folder, run:
```bash
node casestudy.js
```

### Step 4 — Check the output

If the script runs successfully, you will see:
```
Done
```

A file called `CaseStudy_Mozilla.docx` will be created (or overwritten) in the current directory.

---

## Opening the Generated Document

Open `CaseStudy_Mozilla.docx` with any of the following:

| Application | Platform |
|---|---|
| Microsoft Word | Windows, macOS |
| LibreOffice Writer | Windows, macOS, Linux (free) |
| Google Docs | Browser (upload the file) |
| Apple Pages | macOS, iOS |

> **Tip:** For the best rendering of hyperlinks, heading styles, and table formatting, use **Microsoft Word** or **LibreOffice Writer**.

---

## Submitting Your Report

After reading the case study, write your individual report and upload it to the VITyarthi portal.

**Filename format:**
```
CaseStudy_[RegistrationNumber]_[YourName].pdf
```

**Example:**
```
CaseStudy_22BCE1234_RahulSharma.pdf
```

Your report must be **10 to 14 pages** and submitted as a PDF.

---

## Troubleshooting

### Error: `Cannot find module 'docx'`
The `docx` package is not installed or not found. Run:
```bash
npm install -g docx
```
Then try again.

### Error: `node: command not found`
Node.js is not installed. Download and install it from https://nodejs.org.

### The `.docx` file looks garbled or won't open
- Make sure you are opening it with a compatible application (Word, LibreOffice, Google Docs).
- Try re-running `node casestudy.js` to regenerate the file from scratch.

### Permission denied when writing the output file
Make sure you have write permissions in the current directory. On Linux/macOS:
```bash
chmod u+w .
node casestudy.js
```

---

## Reference Links (from the case study)

All hyperlinks in the document are live and clickable. They point to:

| Resource | URL |
|---|---|
| Mozilla Foundation governance | https://www.mozilla.org/en-US/foundation/ |
| Jamie Zawinski's Netscape account | https://www.jwz.org/gruntle/nomo.html |
| Mozilla Public License | https://www.mozilla.org/en-US/MPL/ |
| The Cathedral and the Bazaar | http://www.catb.org/~esr/writings/cathedral-bazaar/ |
| Firefox release history | https://www.mozilla.org/en-US/firefox/releases/ |
| GNU four software freedoms | https://www.gnu.org/philosophy/free-sw.html |
| Web Archive (browser wars era) | https://web.archive.org |

---

## License

This project is submitted as coursework for the VITyarthi Open Source Software course. The case study content is original and written for educational purposes.
