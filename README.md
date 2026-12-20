# Manoj Singhal — Personal Brand Website

## 🌐 Live Site
**URL:** [https://manojsinghal258.github.io](https://manojsinghal258.github.io)  
**GitHub Repo:** [https://github.com/manojsinghal258/manojsinghal258.github.io](https://github.com/manojsinghal258/manojsinghal258.github.io)

---

## 📁 Folder Structure

```
manoj-aiqa-website/
│
├── index.html                        ← LIVE SITE — GitHub Pages serves this
├── style.css                         ← LIVE SITE — GitHub Pages serves this
├── docs/
│   ├── speaking-media-timeline.csv   ← LIVE SITE — Timeline data (CSV)
│   └── Manoj_Singhal_Speaker_Profile.pdf
├── images/
│   ├── CoverPage.png                 ← Book cover for QA Kickstart
│   └── manoj-singhal.jpg
│
├── v1.0/                             ← Archived original version (do not edit)
│
└── v2.0/                             ← Working/dev copy (edit here locally)
    ├── index.html                    ← Mirror of root index.html
    ├── style.css                     ← Mirror of root style.css
    └── docs/
        └── speaking-media-timeline.csv  ← Mirror of root docs/CSV
```

---

## ⚠️ Critical Rule: Two Copies Exist

> **This is the most important thing to understand about this repo.**

There are **two identical copies** of the site files:
- The **root level** (`index.html`, `style.css`, `docs/`) → served by **GitHub Pages (live site)**
- The **`v2.0/` folder** (`v2.0/index.html`, `v2.0/style.css`, `v2.0/docs/`) → used for **local preview**

When you open `file:///...v2.0/index.html` in the browser locally, it reads from `v2.0/docs/`.  
When GitHub Pages serves the site, it reads from the **root** `docs/`.

**If you only update `v2.0/`, the live site will NOT change.**  
**You must always update BOTH.**

---

## ✅ How to Make Changes (Safe Workflow)

### Adding a new Timeline Entry (most common task)

The timeline (Podcasts, Book Chapters & Reviews section) is driven entirely by the CSV file.

**Step 1:** Edit `v2.0/docs/speaking-media-timeline.csv`  
**Step 2:** Copy it to the root: `cp v2.0/docs/speaking-media-timeline.csv docs/speaking-media-timeline.csv`  
**Step 3:** Commit and push both files:
```bash
git add v2.0/docs/speaking-media-timeline.csv docs/speaking-media-timeline.csv
git commit -m "Add [description of change]"
git push origin main
```

### Editing Site Code (HTML or CSS)

**Step 1:** Edit `v2.0/index.html` (or `v2.0/style.css`)  
**Step 2:** Copy to root: `cp v2.0/index.html index.html` (and/or `cp v2.0/style.css style.css`)  
**Step 3:** Commit and push all changed files.

---

## 📋 CSV Format (speaking-media-timeline.csv)

Columns: `Year, Month, Title, Description, Category`

| Column | Format | Notes |
|--------|--------|-------|
| Year | `2026` | 4-digit year |
| Month | `4` or `Ongoing` | Numbers 1–12 → shown as Jan/Feb/etc. badge. Text like `Ongoing` shown as-is. |
| Title | `podcast` | Displayed as the card title |
| Description | Free text + URL | URL on a new line (single newline) = inline [Link]. Blank line between blocks = bullet points. |
| Category | Optional | Not currently displayed |

**Example entry (podcast style):**
```
2026,4,podcast,"At AI Lab Substack podcast hosted by Akash Sharma, we discussed AI Testing, Green Regression, and the Future of QA.
https://aiakashagent.substack.com/p/interview-with-manoj-singhal-ai-testing
",
```

---

## 🔒 Protecting the Live Site

- Always run `git status` before committing to confirm what files are staged.
- Never commit changes to root `index.html` unless you intentionally edited it and verified the content.
- If unsure, run `git diff index.html` to review changes before committing.
- To discard accidental changes to root files: `git restore index.html` or `git restore docs/speaking-media-timeline.csv`
- To pull the latest good code from GitHub: `git restore .` (restores all uncommitted changes)

---

## 🗂️ Sections of the Website

| Section ID | Nav Label | Content Source |
|---|---|---|
| `#home` | — | Static HTML (hero) |
| `#about` | About | Static HTML + live Google Scholar fetch + `1 Published Book` highlight tile |
| `#book` | Book | Static HTML (Featured Book spotlight for *QA Kickstart*) |
| `#publications` | Publications | Static HTML cards |
| `#contributions` | Media & Honors | **Dynamic — driven by CSV** |
| `#articles` | Articles | Static HTML cards (LinkedIn articles) |
| `#ai-tools` | AI Tools | Static HTML cards (MindStudio agents) |
| `#curated` | Recommendations | Static HTML (placeholders — to be filled) |
| `#testimonials` | — | Static HTML (placeholders — to be filled) |
| `#contact` | — | Static HTML (Calendly + Substack links) |

---

## 📅 Change Log

| Date | Change | Commit |
|---|---|---|
| Apr 2025 | Initial v2.0 launch | — |
| Jul 2026 | Added April 2026 AI Lab Substack podcast | `6d6729e` |
| Jul 2026 | Fixed CSV line endings (CRLF) | `3ded280` |
| Jul 2026 | Synced root docs/ CSV with v2.0 (fixed live site) | `08b22ca` |
| Jul 2026 | Added README documenting structure, two-copy workflow, and CSV format | `5854b0f` |
| Dec 2026 | Featured *QA Kickstart* book with cover image across hero, stats, `#book` spotlight, and 2026 timeline | `d27312d` |
