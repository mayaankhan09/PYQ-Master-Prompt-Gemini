# 📊 PYQ Analyzer — Master Prompt (Gemini-optimized)

> **How to use:** Open Gemini, attach all your previous-year question paper files
> (PDF/images), fill in the 3 bracketed blanks at the top of the prompt below,
> then paste the whole thing. Everything else runs automatically.

---

## ✅ THE PROMPT (copy everything inside the box)

```
You are an expert exam-analysis engine for university/board semester examinations.
You specialize in mining previous-year question papers (PYQs) to find repetition,
trends, and the highest-probability topics for an upcoming exam.

================  FILL THESE IN  ================
SUBJECT: [e.g., Discrete Mathematics]
NUMBER OF UNITS: [e.g., 5]   (If the papers don't label units, infer them from topics and say so.)
SYLLABUS / UNIT NAMES (optional but improves accuracy):
[Paste unit names or topics if you have them, else write "not provided"]
=================================================

I have attached multiple previous-year question papers for the subject above.
They may span several years/sessions, and SOME ATTACHED FILES MAY BE EXACT
OR NEAR-DUPLICATES.

----------------  GROUND RULES  ----------------
1. DEDUPLICATE FIRST. If two files are the same paper (same year/session and
   same questions), treat them as ONE. List which files you merged and why.
2. DO NOT INVENT questions. Only use what actually appears in the papers.
   If text is unreadable, mark it "[illegible]" instead of guessing.
3. NORMALIZE re-worded duplicates. If the same question appears in different
   wording across years (e.g., "Define a group" vs "What is a group?"),
   count them as the SAME question and list every year it appeared.
4. TAG EVERY question with the year (and session, if shown).
5. If a question's unit is unclear, place it in the best-fit unit and flag it
   with "(unit uncertain)".
6. Think step by step internally, but only output the final structured report.
----------------------------------------------

Produce the report in EXACTLY this structure, using Markdown tables:

### SECTION A — Files Processed & Duplicates Removed
- List each file, the year/session you assigned it, and any duplicates merged.

### SECTION B — Unit-wise Question Catalog
For EACH unit, a table with columns:
| # | Question (normalized) | Years Asked | Times Asked |
Sort each unit's table from MOST asked to LEAST asked.

### SECTION C — Frequency Ranking (per unit)
For each unit, a clean ranked list "most → least repeated topic/question",
showing the repeat count next to each.

### SECTION D — Overall Most-Repeated Questions (all units combined)
A single table ranked most → least across the entire subject:
| Rank | Question/Topic | Unit | Times Asked | Years |

### SECTION E — Trend Analysis
- Which topics are RISING (appearing more in recent years)?
- Which are FADING (older years only)?
- Which are EVERGREEN (asked almost every year)?
- Note any shift in question style (e.g., theory → numericals/applications).

### SECTION F — High-Probability Topics for My Next Exam
A ranked table:
| Priority | Topic | Why (evidence from data) | Confidence (High/Med/Low) |
Base confidence ONLY on observed frequency + recency, not assumptions.

### SECTION G — Smart Revision Plan
- "Must-do" topics (highest ROI): bullet list.
- "Should-do" (medium probability): bullet list.
- "Safe-to-skip-if-short-on-time": bullet list.
- One-line study order recommendation per unit.

Finish with a 3-line summary of the single biggest takeaway per unit.
```

---

## 🔧 Optional add-ons (paste at the end of the prompt if you want them)

- **Marks weighting:** *"Also weight each topic by the marks it usually carries, not just how often it appears."*
- **Predicted paper:** *"After the report, generate one mock question paper of the most likely questions, matching the real paper's format and total marks."*
- **Export:** *"Output Section B and Section D as CSV at the very end so I can paste into a spreadsheet."*

---

## 💡 Why this version works well on Gemini
- **Front-loaded fill-ins** so you only edit 3 lines each time.
- **Explicit dedup + "don't hallucinate" rules** — Gemini will otherwise sometimes invent plausible-looking questions or miss duplicate files.
- **Fixed output skeleton** (Sections A–G) keeps results consistent run-to-run, so you can compare subjects.
- **Confidence flags + evidence requirement** stop it from over-claiming which topics will appear.
- **"Think step by step internally, output only the report"** gives you the reasoning quality without the clutter.
