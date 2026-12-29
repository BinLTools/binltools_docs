> **📌 Two guides, two jobs.** For what FFT does today and the rules behind it, see [FFT — How It Works](https://claude.ai/artifact/W7u5DM3w3YRWX7CRZ6AoDT) — always current, updated with every release. This page is the **step-by-step tutorial with screenshots**. It matches FFT **v2.12.1** (December 2026).

## Introduction
File Formatting Tool (FFT) is a Microsoft Word add-in. It formats regulatory documents for health authority submissions faster, more consistently and with fewer mistakes.

FFT is made for documents that:
- Follow the eCTD structure
- Contain many tables, figures and cross-references
- Are revised and re-formatted often

Three advantages:
- Works directly inside Word
- Works on any Word document
- Keyboard-driven: one key per paragraph

FFT supports three regions. Pick the region first, and the page size, fonts, captions and document list follow:
- **US** — eCTD Modules 1–3, USPI, General / SOP
- **EU** — SmPC, General / SOP
- **JP** — NDA Module 2, Module 1 (1.6 translated labels), General

Once FFT is opened in Word, it appears as a task pane on the right side of the document.

## Sign In (since v2.0)
![48](/fft_user_guide/images/48.png)

FFT asks you to sign in the first time on a computer.

1. Click **Create account**, enter your work e-mail and a password (8 characters or more), click **Create**.
2. A 6-digit code arrives by e-mail from fft@binltools.com (check junk the first time). Read it at your own pace — the pane waits.
3. Type the code and click **Confirm**.

- TopAlliance colleagues and pre-registered partner users are activated at once. Anyone else sees **Awaiting approval** until TopAlliance activates the account; the pane updates by itself.
- You stay signed in on that computer. The top of the pane shows your e-mail and organization, and the days left when the licence has 30 days or fewer.
- **Sign out**: Settings → Sign out. **Forgot password**: on the sign-in screen, enter your e-mail, type the code from the e-mail, choose a new password.
- Licences belong to an organization (TopAlliance, a partner company). When a licence expires the pane says so and Step 1 stops loading styles; contact TopAlliance to renew.

Two web pages use the same account:
- **[binltools.com/fft/script.html](https://binltools.com/fft/script.html)** — the **FFT Script** page — runs the JP page-grid script, the label scripts and the Heading list repair (JP and US) on uploaded files, one or several at a time (the old finalize.html address redirects). Each script card lists what changes in the file, one line per change, with one example. No Python needed; each result downloads by itself; files are processed in memory and not stored.
- **[binltools.com/fft/admin.html](https://binltools.com/fft/admin.html)** is the administrator's page: accounts, organizations, seats and announcements.

## The Pane
Before formatting, get to know the pane.

### Announcements
![11](/fft_user_guide/images/11.png)

Version updates, known issues and new features are posted here. Click the bell at the top left to open the board.

A **red dot** on the bell means there is an announcement you have not opened yet on this computer. It clears when you open the board.

### Shortcut Pill
![12](/fft_user_guide/images/12.png) ![13](/fft_user_guide/images/13.png) ![44](/fft_user_guide/images/44.png)

The pill at the top of the pane shows whether the style keys are active. It has three states:

| Pill | Meaning |
|---|---|
| Grey **Shortcut Off** | Keys are off. Click the pill to turn them on. |
| Green **Shortcut On** | Keys are on. Click a paragraph, press N to navigate, apply a style. |
| Amber **Shortcut Paused** | You are typing in the document. Keys are inactive there. Click back into the pane and the pill turns green again. |

- Only clicking the pill changes On / Off. Your choice is remembered on this computer.
- On a new computer the pill starts **Off**. Click it once.
- Every key also exists as a button, so the pill is never required.

### Settings
![14](/fft_user_guide/images/14.png)

Click the gear icon in the top-right corner of the pane.

- **About** — version number, **Sign out**, a **Documentation** button (opens the guide list on binltools.com: install guide, this user guide, FAQ) and an **FFT Script** button (v2.10.3: opens the FFT Script page in your browser, on the region chosen in Step 1).
- **Notifications** — how long messages stay on screen (seconds), and whether to show success / warning / error messages.
- **Shortcuts** — click a key box, press the new key, then **Save**. **Reset to Defaults** restores the original keys. See 2.1 for the default keys.

💡 Tips:
- Heading keys **1–6** are fixed and cannot be changed.

### Version and Build Stamp
The pane header shows `Ver. 2.12.1 · <build stamp>`. If the stamp is older than the latest announcement, Word is running a cached copy of the pane. See FAQ #1 (close Word, clear the add-in cache).

### Running Bar and Result Messages
Every button shows a blue **running…** bar while it works and ends with a result message — even when there was nothing to do (for example "no highlighted text found"). Green success messages disappear after 3 seconds. When a message names the **FFT Script page**, the words are a link (v2.10.3): click it and the page opens on the script the message is about. Such a message stays at least 10 seconds, and no message disappears while your pointer is on it. Detailed results (for example the list of words 2.5 changed) stay under the button.

![36](/fft_user_guide/images/36.png) ![49](/fft_user_guide/images/49.png)

### Three Tabs: Configure, Format, Finalize
![15](/fft_user_guide/images/15.png)

The tab bar at the bottom of the pane has three tabs, worked left to right. **Format** and **Finalize** unlock after Step 1 is submitted.

## Before You Start
- **Remove tracked changes and comments** from the document: File → Info → Check for Issues → Inspect Document → Remove All (Comments, Revisions and Versions).
- **Translated documents: translate first, format last.** Translation tools break Word fields. Run FFT on the final translated text.
- **Tag the document title as Heading 1 first** in a new document. The heading numbers hang off it.
- **Changing the region** of an already formatted document needs a fresh document, because styles already in the document win over newly loaded ones. **Changing the module** does not — just re-run Step 1.

## Step 1 Configure
Step 1 tells FFT what the document is. FFT then loads the styles, sets the page and margins, and writes the header and footer.

![16](/fft_user_guide/images/16.png)

### 1.0 Select Region
Choose where the document will be submitted: **US**, **EU** or **JP**. The region is remembered on this computer.

### 1.1 Choose Module Category
The list depends on the region:

| Region | Categories |
|---|---|
| US | General · Module 1 · Module 1 Regional · Module 2 · Module 3 |
| EU | General · EU Regional |
| JP | General · Module 1 · Module 2 |

"General" means non-CTD documents: regular_1 and regular_1.0 (heading numbering 1 / 1.0), SOP, and — US and EU — **Protocol** and **ICF**, which load the regular template and preset the page header (1.3).

### 1.2 Choose Specific Module
Pick the exact document.

| Category | Documents |
|---|---|
| General (US / EU) | regular_1, regular_1.0, SOP |
| General (JP) | regular_1, regular_1.0 (A4, 25 mm, Japanese styles; no SOP) |
| US Module 1 | 1.6.1, 1.6.2, 1.9.4, 1.12.14, 1.20 |
| US Module 1 Regional | USPI |
| EU Regional | SmPC |
| US Module 2 | 2.2, 2.3.S, 2.3.P, 2.3.A, 2.4, 2.5, 2.6.1–2.6.7, 2.7.1–2.7.4 |
| US Module 3 | every 3.2.S.x, 3.2.P.x and 3.2.A.x document |
| JP Module 2 | 2.2, 2.3.S, 2.3.P, 2.3.A, 2.3.R, 2.4, 2.5, 2.6.1–2.6.7, 2.7.1–2.7.6 |
| JP Module 1 | 1.6 — translated foreign labels (see the JP chapter) |

- regular_1 numbers headings 1 / 1.1 / 1.1.1. regular_1.0 starts at 1.0.
- CTD modules number headings with the module prefix: 2.5 → 2.5.1 → 2.5.1.1.
- USPI and SmPC keep their fixed, typed section numbers (FDA PLR / EMA QRD). FFT never auto-numbers them.

### 1.3 Page header
Four boxes, laid out like the header itself. What they show depends on the kind of document (v2.8.12):

**CTD module** (2.5, 3.2.S.4.1, …):

| Left column (remembered on this computer) | Right column (fills in from the module) |
|---|---|
| Company Name | Line 1 — "Module 2 Common Technical Document Summaries" |
| Drug Name | Line 2 — "2.5 Clinical Overview" |

The right boxes are refilled with the module titles whenever you change the module, so a CTD document needs no typing. An empty left box shows its grey hint and writes nothing into the header.

**General document** (regular_1 for a protocol, regular_1.0 for an ICF, SOP): nothing is preset, because a study number, a file name or a version line changes with every document. The boxes show grey hints and you type what this document needs:

| Left column | Right column |
|---|---|
| Company Name (remembered) | *Study no.* (SOP: *SOP no.*) |
| *File name* (per document, e.g. Main ICF) | *Version: Date: Month DD, YYYY* |

An empty box writes nothing. The footer is always "Confidential … Page N". JP: the boxes change to match the partner's header — line 1 is **Product** and the **module title** (unchanged for CTD modules), the company is not shown, and line 2 (a free left text and a right text) is written only when you fill one of its boxes; a JP general document shows the same hints as above.

The header stays on one line on any paper size since v2.8.12. If a document formatted earlier shows a two- or three-line header on A4 paper ("TopAlliance … Biosciences" spread over the line, the number below it), re-run Step 1.

### Layout
Open the **Layout** section to control what Step 1 loads.

![17](/fft_user_guide/images/17.png)

#### Load Template
FFT styles (named "FFT …" in the Styles pane) only need to be loaded once per document.

- **ON** (first time): loads the FFT styles, header and footer for the selected module.
- **OFF** (reopening a formatted document): keeps what is there and lets you go straight to Step 2. Choose the module and click **Submit**: nothing in the file changes (since v2.10.5 Track Changes is also left as it is), the pane only learns which module the file is.

#### Load Header / Load Footer
![18](/fft_user_guide/images/18.png) ![19](/fft_user_guide/images/19.png)

- **ON**: FFT writes the predefined header / footer for the module.
- **OFF**: the document's existing header / footer is kept.

Turn these OFF when the document already has an approved header / footer.


**Footer: Page N of M** (switch under Load Footer, off by default): the footer reads "Page 3 of 26" instead of "Page 3", as CRO reports and CSRs do. Leave it off for CTD modules.

#### Insert Section Skeleton (USPI and SmPC only)
![37](/fft_user_guide/images/37.png)

- **ON** for a new document: inserts the fixed section list (FDA PLR sections 1–17 / EMA QRD sections 1–10).
- **OFF** when reformatting an existing document.

#### Margins
Margins fill in automatically when you pick a module. You can still edit them before Submit.

| Document | Margins |
|---|---|
| US CTD modules | 1 / 0.67 / 1.1 / 0.9 in (top / bottom / left / right) |
| USPI | 1 in all round |
| SmPC | EMA QRD preset (0.79 in top/bottom, 0.98 in left/right) |
| JP | 25 mm all round, A4 page |
| JP 1.6 labels | Page, margins, header and footer stay as in the source |

### Submit
Click **Submit**. FFT loads the styles, sets the page and margins, and writes the header and footer. Track Changes is switched off while it loads (a template load is not review content).

💡 Tips:
- **Wrong module number?** Re-run Step 1 with the right module. Headings renumber in place.
- **Wrong region?** Start from a fresh document.
- **Wrong template loaded?** Delete the FFT styles (Styles → Manage Styles → Import/Export → select all FFT styles → Delete), then run Step 1 again.
- **JP, and the file was formatted with FFT (US) before translation?** Nothing to do (v2.8.0). Step 1 moves the US FFT styles to the JP ones — headings, body text, bullets, table cells, notes — numbers the headings from the module and rebuilds every caption that has a live number ("Table 2.3.P-1", or a typed "表1") as `表 2.3.P-1. Title`. The result line under Submit says how many headings and captions it took over. The US styles stay in the file and do no harm: do **not** delete them.
- **JP adoption and body text (v2.8.8):** the US body style ("FFT Normal 2") becomes **FFT JP Normal** (key `x`, first-line indent), the JP default for body text. Press `c` yourself on a paragraph that must not indent (a continuation line under a list, a lead-in). Before 2.8.8 the adoption put the body on key `c`.
- **JP, figures show as a thin strip after Submit?** Not since v2.8.7. The JP body styles use an exact line height (the 38-line grid) and Word cuts an inline picture down to it; Step 1 now gives every paragraph that holds a picture single line spacing and says so in the result line ("Figures: N inline picture paragraph(s) set to single line spacing"). The FFT Script page's *Page grid & tables* does the same, so a file finished by script is covered too. Floating pictures (Top and Bottom) are not changed.

## Step 2 Format
Step 2 formats the content. It opens after Step 1 is submitted.

Step 2 has five sections:
- 2.1 Styles — headings and paragraphs
- 2.2 Table Cells — tables, in one click or by rectangle
- 2.3 Normalize Symbols — full-width symbols → English (not for JP)
- 2.4 Clean Leftover CN Fonts — Chinese fonts on translated text (JP only)
- 2.5 Scientific Typography — italics and subscripts; no word is changed (v2.12.0)

**Work in this order: 2.1 → 2.2 → 2.3 / 2.4 → 2.5.** 2.5 restores an italic that covers a whole cell after 2.2.

💡 Tips:
- A style key can be undone with Ctrl + Z.
- 2.3, 2.4 and 2.5 work on the whole document. The text edits of 2.3 and 2.4 land as **tracked changes** — review them in Track Changes rather than undoing. 2.5 changes no word (v2.12.0).

### 2.1 Styles
![20](/fft_user_guide/images/20.png)

Each style has a button and a key (shown in grey on the button). Both do the same thing.

#### Available Styles

| Key | Style | Use for |
|---|---|---|
| X | Normal | Body text |
| C | Normal 2 | Body text, second form (JP: without first-line indent) |
| 1–5 | Heading 1–5 | Section headings, numbered automatically (2.5, 2.5.1, …). A number typed in the text that equals the automatic one — also without its dots ("27313" under 2.7.3.1.3) — or is its tail ("3.2" under 2.7.2.3.2, a source numbered inside its module), is removed once the number is attached; a different one stays and the pane warns "typed as … but numbered …" (check the level) |
| A | Appendix Heading | Same look as NoNum Heading, no number, listed in the TOC (US/EU at level 1; JP at the module title's level — use it for 略語及び略号一覧). Older document? Re-run Step 1 first |
| 6 | NoNum Heading | Heading without a number, never in the TOC (all regions since v2.6.4) |
| T | Table Title | Table caption — inserts the prefix and auto-number |
| E | Table Note | Note line under a table. A numbered or bulleted note keeps its number (v2.10.1) |
| F | Figure Title | Figure caption — inserts the prefix and auto-number |
| B / H / U | Bulletpoint1 / 2 / 3 | Bullet lists (• → o → ▪) |
| V / G / Y | Numbering1 / 2 / 3 | Numbered lists (US: 1. → a. → i. · JP: （1） → 1） → a)). A marker typed in the text ("(1) ", "1. ") is removed. To start a section at 1: tag the whole list, right-click its first item → Restart at 1 |
| Shift + H | Highlight | Cyan highlight on the selected text — marks a spot to check in 3.1 |

The same key applies the correct regional style: **1** is FFT Heading 1 in a US document and FFT JP Heading 1 in a JP document.

Keys without a button:

| Key | Action |
|---|---|
| N | Navigate — select the paragraph under the cursor |
| → / ← | Next / previous paragraph |
| Backspace | Delete the selected paragraph |
| Shift + B / I / U | Bold / italic / underline the selected text |
| Shift + → / ← | Next / previous highlight (Step 3.1) |

All keys except 1–6 can be changed in Settings.

#### Method A — Keyboard (Recommended)
Format the whole document without touching the mouse.

Three principles:
- One key = one style.
- One paragraph at a time. Tables and figures are skipped.
- Keys work only while the pill is green **Shortcut On**. A key formats the selected paragraph, or — since v2.10.4 — the paragraph the cursor is in.
- Step 1 first (v2.10.5). In a pane you have just opened, choose the module and click **Submit** before the first key; otherwise the key stops and says "Step 1 first".
- Keys run one at a time, in the order you press them (v2.10.5). If the pane says it is still working, wait a moment and press again.

![12](/fft_user_guide/images/12.png) ![13](/fft_user_guide/images/13.png)

#### 1. Place the cursor ####
Click inside the paragraph to format. Plain text only — not a table or figure.

![21](/fft_user_guide/images/21.png)

#### 2. Turn shortcuts on ####
Click the pill so it shows green **Shortcut On**. Click once inside the pane if the pill shows **Paused**.

![13](/fft_user_guide/images/13.png)

#### 3. Navigate to the paragraph ####
Press **N**. FFT selects the paragraph under the cursor. Since v2.10.4 this step is optional: a style key pressed with the cursor in a paragraph selects that paragraph by itself. An empty paragraph is left alone ("No text in this paragraph").

![22](/fft_user_guide/images/22.png)

#### 4. Apply the style ####
Press the key of the style. The style is applied at once and the selection stays on the paragraph.

![23](/fft_user_guide/images/23.png)

#### 5. Move to the next paragraph ####
Press **→**. Repeat steps 4 and 5 to the end of the document.

#### Method B — Buttons
- Click inside a paragraph.
- Click the style button in the pane.

![24](/fft_user_guide/images/24.png)

#### Captions and Auto-Numbering
**T** and **F** insert the caption prefix and a live number in front of the title:

| Region / document | Table caption |
|---|---|
| US CTD module | Table 2.5-1 |
| USPI / SmPC | Table 1: |
| General / SOP | Table 1 |
| JP | 表 2.5-1. |
| Module 2.7.6, US and JP (v2.9.2) | Table 2.7.6.5-1 / 表 2.7.6.5-1. — numbered per study |

- Inserting a caption in the middle of the document renumbers the ones after it.
- **Module 2.7.6 numbers per study (v2.9.2).** In the synopses of individual studies every study counts its own tables and figures: 表 2.7.6.5-1, 表 2.7.6.5-2 … then 表 2.7.6.6-1. Tag the study headings first (2.7.6.1, 2.7.6.2 … with key **2**), then press **T** / **F** on the captions: FFT takes the study number from the nearest numbered heading above the caption. A caption added before a study's first table becomes -1 and the others move up. If two captions of one study both read "-1", press **T** on either one. With no study heading above the caption the number is 表 2.7.6-n and the pane tells you: add the heading, press the key again. Give every caption its own paragraph directly above its table, and do not copy a caption's number from another caption — press the key.
- Table captions go above the table, figure captions below the figure. **Japanese files (v2.11.0):** the figure caption stands directly under the figure, in front of any source or note line (the partner's rule). Type or move the caption there before pressing **F**; the Document check warns about a caption above its figure or behind the notes.
- Bold, indents, list numbers and font colour inherited from the surrounding text are removed when the key is pressed (a caption typed after a blue link no longer stays blue).
- **Typed prefix:** if the title already starts with its own label — "表 2.4-4：", "Table 2.4-4:", or a plain "表 2：" / "Table 1:" without a module number — the typed prefix is removed for you, whatever number it carries (v2.1.12, plain labels v2.6.3). The live number is the one FFT inserts; it moves when a caption is added before it. When the typed number was different, the toast says so ("Typed 図 2.6.2-1 removed — now numbered 2"): check the mentions of that figure in the text, 3.3 links them to the new number.
- JP: the caption paragraph is also freed of a Japanese font inherited from the heading above (表 in ＭＳ ゴシック), as long as Track Changes is off at that moment; with tracking on, 2.4 and the finishing script do it later.
- The lists of tables and figures (3.4) collect captions by their number field. A number typed by hand will not appear in the lists.

#### Style Not Applying?
- The paragraph still carries direct formatting from its source (common in translated text). Click in it and press **Ctrl + Space** in the document.
- If a style is missing from the document, FFT imports it when you press the key (brief "importing…" notice). No fresh document needed.
- Heading indents still wrong? See FAQ #2.
- Heading style applied but no number (no "2.7.2", "2.7.2.1")? Since v2.6.8 the key rebuilds the heading list itself and reports "Heading list rebuilt — N heading(s) numbered". Since v2.10.2 the same holds for General documents (a protocol as regular_1, an ICF as regular_1.0): Step 1 says "Heading list: linked" or "dropped", and the first heading key rebuilds it. If it still happens, see FAQ #12.
- One heading key and all the OTHER headings lost their number? Fixed in v2.10.4. On an older build: press **Ctrl+Z** at once and do not save. See FAQ #16.

### 2.2 Table Cells
Tables are skipped by the paragraph walk. They are formatted here — a whole table in one click, or a block of cells by rectangle.

![45](/fft_user_guide/images/45.png)

**Table type** (above the font box, since v2.2.0) fills the boxes for you:
- **Standard table** — 10 pt; font and size stay editable.
- **略語一覧** (JP) — 10.5 pt, single spacing, 0 before / 0 after: the approved layout of the abbreviations table. The boxes are locked. Its alignment to the line grid cannot be set from the pane — the JP page-grid script does that (see the JP workflow).
- **Custom…** — font, size, **line spacing** (12 = single), **space before** and **after**. One table that needs 9 pt: pick Custom, type 9. An empty box leaves that setting to the FFT table style.

Set the **Font** (type "Ti" and pick Times New Roman from the list; the box previews the font) and **Size** (default 10 pt) next. The box sets the Latin font only; in JP documents Japanese text keeps ＭＳ 明朝 from the FFT JP table style.

#### Whole table (recommended)
1. Click inside any cell of the table.
2. Set **Header rows** (default 1; use 2 for a two-row header).
3. Click **Format whole table**.

What FFT does:
- Header rows → **Header** cells (bold, centred) and repeat on every page.
- Cells that hold only a value → **Numerals** (centred): "27.7", "1.75 ± 3.5", "23.7–42.43", "98%", "n=4", "NC".
- Cells the source already centres → **Numerals** (centred), so the layout follows the English.
- Everything else → **Text** (left): words, study numbers ("2352-13085"), values with words ("3 Male, 3 Female", "100 mg/kg, Q2W").
- Keeps what the source meant: indents that show hierarchy (Sex → Female / Male), typed leading spaces, bullets inside cells, and bold, italic, underline and colour — also when they cover the whole cell.
- Merged cells are handled from the table's own grid. Cells that Word refuses, nested tables and rows it cannot read are listed under the button, not guessed.
- Track Changes is switched on. Every cell's text is compared before and after; if anything differs the pane names the cell (2.2 never edits text — Ctrl + Z undoes a run).

The result list under the button shows the cells per type and the checks.

#### Manual: a block of cells
For tables the automatic roles do not fit (a label-and-value table, an odd layout):

![46](/fft_user_guide/images/46.png)

#### 1. Start of the block ####
Click in the top-left cell and click **Submit**.

![27](/fft_user_guide/images/27.png)

![28](/fft_user_guide/images/28.png)

#### 2. End of the block ####
Click in the bottom-right cell.

![29](/fft_user_guide/images/29.png)

#### 3. Apply ####
Click **Header**, **Text** or **Numerals**. The rectangle is taken in grid columns, so a merged cell inside it is formatted once. A Header block that starts at the first row also sets the repeat-on-every-page flag.

![31](/fft_user_guide/images/31.png)

![32](/fft_user_guide/images/32.png)

💡 Tips:
- Bold, italic, underline and colour are left as found in Text and Numerals cells (crucial values often are bold in the source); only Header forces bold. Use Word to clear formatting where you do not want it.
- JP: every cell is centred vertically; US / EU text cells sit at the top.
- Run 2.2 before 2.5.

#### 2.2.4 Table Style in Word
![33](/fft_user_guide/images/33.png)

- Click in the table → **Table Design** → choose a style. **Table Grid** is recommended for most tables.

#### 2.2.5 Table Layout in Word
- Alignment → Cell Margins: cell padding and spacing.

![34](/fft_user_guide/images/34.png)

### 2.3 Normalize Symbols
![38](/fft_user_guide/images/38.png)

One click converts full-width symbols in the whole document to English ones, in body text and in table cells:
- （ ） → ( )
- ， → ,
- 。 → .
- ： → :
- also ！？；、“”【】＞＜

- Each symbol is replaced on its own (v2.8.11): the words around it keep their formatting, so C<sub>max</sub> stays subscript, links and fields stay links and fields. Before 2.8.11 the whole paragraph was rewritten and lost its sub/superscripts.
- Changes are tracked. Review them in Track Changes.
- A symbol inside a field (a cross-reference, a caption number) is left as typed and counted under the button.
- Ran it before 2.8.11 and the subscripts went? Reject that run's tracked changes, then run it again.
- Disabled for JP: Japanese full-width punctuation is correct and must stay.

### 2.4 Clean Leftover CN Fonts (JP only)
![39](/fft_user_guide/images/39.png)

Translated text often keeps Chinese fonts (DengXian, SimSun, YaHei, 游明朝…) from the source. One click removes them from body paragraphs and captions so the Japanese template fonts apply.

- Tables and figures are never touched.
- Changes are tracked. Paragraphs FFT cannot edit (inside tables, field results) are reported as skipped.
- Fast since v2.8.2: the document is scanned once and only the paragraphs that carry a leftover font are rewritten. A 6,600-paragraph 2.3.P took twenty minutes before; now it takes well under one. The running message says how many paragraphs are being cleaned.
- Files with large figures (v2.8.9): the scan reads the document in chunks and skips the figure paragraphs, so a module with vector figures of tens of megabytes (the 2.3.S) no longer stalls the pane for minutes.
- Greyed out outside JP.

### 2.5 Scientific Typography
![40](/fft_user_guide/images/40.png)

One click sets scientific typography in the whole document. **Run it after 2.2.** It changes the look only: no word, sign or number is changed (v2.12.0).

The result list ends with the time it took and its slowest steps (v2.10.0), for example "Time: 95 s · slowest: subscripts 40 s, table colour 22 s". If 2.5 feels slow on a large file, send us that line.

Every region:
- *in vivo*, *in vitro*, *ex vivo*, *in situ*, *in silico*, *de novo* → italic
- EC50, T1/2, Cmax, Vd, KD, AUC0-168h, MRT0-last, AUC0→∞ → subscripts
- Inside tables too
- A subscript the translator faked by shrinking the digits ("50" at 6.5 pt, not a real subscript) is first restored to the size of the text around it, so it no longer comes out tiny. Subscripts that already exist are left alone and counted separately ("Already sub/superscript, left alone").

JP adds:
- The sign after CD4 / CD8 / CD3 / CD95 set plain — never superscript, the partner's 2.4 standard (also in tables; "CD4+/CD8+ signs set plain: N" in the list)
- Stray blue study numbers in tables back to black. The reference list is not coloured (v2.10.9): only a link is blue
- A count of the semicolons inside Japanese sentences ("Semicolons in JP text: N — review by hand"); nothing is changed

**No longer done by 2.5 (v2.12.0):** citations in one form ("Rosenberg et al. 2016"), ～ ranges, the en dash in English ranges, the space between number and unit, the middle dot in unit products (μg·h/mL), "ug" → μg, Symbol-font Greek letters, and the dash in the reference list. These are changes to the words. They are made at the translation stage (the Regulatory Translator), where they are checked against the source, and a file arrives at FFT with them already in place. A file sent to us for formatting only keeps its words as its author wrote them. If you see such a thing in a file, tell the tool team; do not expect 2.5 to change it.

While it runs, the bar at the top names the step it is on — "2.5 · 3/6 PK subscripts" (v2.8.11). Only the steps for the region are counted: three under US/EU, six under JP.

What you see afterwards:
- **Italic, subscript and colour are not tracked** — Word does not record formatting made by an add-in. The list under the button names every word FFT italicised or subscripted.
- FFT never highlights text (v2.8.6).

## Step 3 Finalize
Step 3 builds the document-wide structures. Work the four sections in order; the TOC is always last.

Before you start: Steps 1 and 2 are complete for the whole document.

### 3.1 Highlights
![35](/fft_user_guide/images/35.png)

Lists every highlighted spot in the document — your own marks (Shift + H + H) and any colour a reviewer added by hand. FFT itself adds no highlights (v2.8.6); what it is unsure about is named in the result of the step that found it.

- Click **Load Highlights**. The counter shows "n / N". The list appears in seconds, however long the document (v2.1.13: the document is read once, not paragraph by paragraph; v2.8.9: in chunks that skip the figure paragraphs, so large figures no longer stall it — a highlight inside a figure paragraph is not listed).
- Click an item to jump to it, or use **Previous / Next** (Shift + ← / Shift + → while shortcuts are on).
- Fix or clear each spot.

Run 3.1 **before 3.3** (clears the marks from 2.5) and **again after 3.3** (its unclear cases).

### 3.2 Bookmarks
![47](/fft_user_guide/images/47.png)

One click creates a bookmark for every entry in the reference list. Cross-references to literature use these bookmarks.

FFT:
- Finds the heading **References** / 参考文献 / 引用文献 / 文献 (any FFT Heading or NoNum Heading style). The list ends at the next heading.
- Bookmarks every entry as **FirstAuthor_Year** (for example Ying_2022). Duplicates get _2, _3. The year is the first standalone year in the entry; digits inside a trial name such as GEM20110714 are ignored (v2.7.8).

#### Step by Step
1. Make sure the References heading uses an FFT Heading style.
2. Finalize → 3.2 → **Add Bookmarks**.
3. The pane reports how many bookmarks were created and verified ("no reference list" if none was found). If it says some were **not found afterwards**, save a local copy with AutoSave off and run 3.2 again — 3.3 cannot link citations without them.

💡 Tips:
- Clicking twice does not create duplicates. Ctrl + Z undoes it.
- The bookmarks appear in Word → Insert → Bookmark.
- Literature is linked by bookmarks; tables and figures are linked by their caption fields. 3.3 handles both.

### 3.3 Cross-references
![41](/fft_user_guide/images/41.png)

Three buttons.

#### Link Mentions
Turns typed mentions in the body text into live links:

| You wrote | Becomes |
|---|---|
| "Table 2.5-1", "表 2.4-1" | A reference to the caption. Renumbers if captions move. |
| "(Smith et al., 2020)", "（Bray et al., 2024）" | A link to the reference entry (run 3.2 first). Your text stays as typed. |

- One pair of parentheses can hold several citations; each is linked separately.
- Unclear cases (no matching caption, two entries for the same author and year, no matching heading) are left as typed and named in the result message — "3 mention(s) not linked, check by hand: Table 2.7.4-9 (no caption); Smith 2020 (two entries)".
- "No reference bookmarks in the document" in the result means 3.2 was not run on this file (or did not take): run 3.2, then Link Mentions again.
- Reference entries never cited in the text are counted — a quick way to find a spelling mismatch.
- **A link stays with its table (v2.9.3).** Add a table or figure in the middle of the document and run 3.3 again: the links made earlier still point at the tables they were made for, and show the new numbers after **Update All Fields**. Pressing **T** / **F** again on a caption keeps the links to it. (Before v2.9.3 a second run could move earlier links to the wrong table: in a document where tables were added after 3.3 had been run, check the table and figure mentions once.)
- Body text only: never tables, captions, the TOC or the reference list. Changes are tracked.

Manual equivalents in Word: Insert → Cross-reference → Table / Figure → Only label and number; Insert → Link → Place in this document → the Author_Year bookmark.

#### Linking a citation by hand
FFT links a citation as a **hyperlink to the bookmark on the reference entry** (3.2 names it `Surname_Year`, e.g. `Petroff_2003`), not as a cross-reference field. When a citation stays unlinked — typically because the surname is spelt differently in the list ("Wafula" in the text, "Walfula" in the entry) — do the same by hand:

1. Select the citation text, e.g. `Wafula et al. 2009` (without the parentheses).
2. **Insert → Link** (Ctrl+K) → **Place in This Document** → under *Bookmarks* pick the entry's bookmark (`Walfula_2009`) → OK.
3. Set the font colour to blue and remove the underline (or leave Word's Hyperlink style if the document uses it).

**References → Cross-reference → Bookmark** is not the right tool here: it inserts a field that *copies the bookmark's text* (the whole reference entry) at the cursor instead of turning the typed citation into a link.

#### Link Sections
Turns section mentions ("2.5.4", "5.3.5.3") into links, following the region's convention:

| Mention | US / EU | JP |
|---|---|---|
| A section of this document (e.g. 2.5.4 inside the 2.5) | Blue live link to the heading | The form is "2.5.4項": the number becomes a blue live link to the heading, 項 stays outside the link. A typed "M2.5.4" or "[M2.5.4]" is left as typed and listed |
| A section of another document, Modules 1–3 | Number turns blue; the link is made in docuBridge at publishing | The form is [M2.7.4]: M and the number are set blue, the brackets black. It is not a link in this file. Another form ("2.6.2項", "M2.7.2の3.2.3.1項") is left as typed and listed |
| A document of Module 4 or 5 | Number turns blue | The form is M5.3.5.1, black, no brackets: a blue one is set black. "[M5.3.5.1]" is left as typed and listed. A bare "5.3.5.1" is left as typed |

This is the form the Japan partner confirmed in December 2026 (v2.11.0).

- **Link Sections gives the link and the colours. It does not write the words (v2.12.0).** A reference typed in another form is left exactly as typed; the result says how many, each with the form it should read ("[M2.5.4] → 2.5.4項"), and the Document check lists them. The words are written at the translation stage (the Regulatory Translator); after that, run Link Sections again. In a file sent for formatting only, RA decides whether the words change.
- **Table cells**: a reference in the confirmed form gets its link or colours; one in another form is counted and listed, like in running text.
- Also left as typed and named in the result: a bracketed list ("[M2.7.3.2.1及びM2.7.3.1]"), a section number this document has no heading for.
- Needs a numeric module from Step 1. USPI, SmPC and SOP show a warning.
- Only mentions with three or more segments are linked ("2.5" alone could be a dose).
- Figure and table numbers are not section mentions: in "図 2.6.1-1" or "Table 2.6.1-3" the number belongs to Link Mentions, so it gets one link, to the caption (v2.1.11).
- "N mention(s) left as typed next to tracked changes" in the result: accept the tracked changes in that paragraph, then run Link Sections again (v2.10.5).
- "N number(s) that are not CTD sections left as typed" in the result (v2.10.7): the number has the look of a section but the CTD has no such section — for example "3.2.2.1項" in a sentence taken from another document (there it is a section of that document), or "Table 3.2.3" of a study report. FFT leaves it exactly as typed. If it is a section of another module, write it in the confirmed form ([M2.7.2.3.2.2.1]) and run Link Sections again.

#### Update All Fields
Refreshes the fields in one click: cross-references, caption numbers and the TOC.

Since v2.10.5:
- Fields inside tables are left alone (a caption number inside a table is still refreshed).
- A cross-reference whose target no longer exists keeps its text. The result names it — link it again. (It used to turn into "Error! Reference source not found.")
- The TOC, table list and figure list keep the FFT look after the update, and table / figure links stay blue.

💡 Tips:
- Numbered (Vancouver) reference lists: make the list a numbered list (**V**) and use Word → Insert → Cross-reference → Numbered item. Link Mentions is for author-date citations.
- If the result says the contents entries could not be put back on the FFT styles, delete the three lists and click **Add TOC** again (3.4).

### 3.4 Table of Contents
![42](/fft_user_guide/images/42.png)

One click builds the **Table of Contents**, **List of Tables** and **List of Figures** from the FFT headings and captions.

#### Step by Step
1. All headings and captions carry FFT styles.
2. Put the cursor where the lists should go.
3. Finalize → 3.4 → **Add TOC**.

- A list with nothing to list is skipped (the pane says so).
- The lists are not tracked changes (v2.10.6). If Track Changes is on, FFT pauses it while it builds the lists and switches it back on afterwards — the result says "Track Changes is on again". If it was off, it stays off.
- JP (v2.9.0): the 目次 follows the partner's own template. A heading's level is the number of parts in its number — "2.5" is level 2, "2.6.3" level 3, "2.6.3.1" level 4 — and the 目次 lists six levels, down to the sixth part (2.5.1.1.1.1, 2.6.3.1.1.1). The 目次 / 表一覧 / 図一覧 titles sit at level 1, flush left; 略語一覧 at the module title's level. Entry indents, the 6 mm right indent and the page-number column are the partner's. Step 1 writes the levels for the module you chose, so on an older document re-run Step 1, then delete the 目次 and add it again.
- JP: after Add TOC the pane reminds you of the finishing script (see the JP chapter).

💡 Tips:
- **Do not right-click → Update Field on the TOC.** Word rebuilds it in its default look. Delete the three lists and click **Add TOC** again instead.

### 3.5 Check and Finish
The last step before a file leaves your desk (v2.10.0). Save the document, click **Open Script Page**: the FFT Script page opens on the **Document check** card for your region. Drop the saved file and click **Run**.

- **Nothing in the file changes.** You get a report on the page and a copy as a text file.
- **Errors** must be fixed: a caption number used twice, a caption series that does not run 1, 2, 3, a caption typed inside another paragraph, a link whose target is gone, "Error! Reference source not found", a broken field, a footnote without its mark.
- **Warnings** are for you to look at: the 目次 or a list out of date, comments, tracked changes or highlights still in the file, paragraphs not on an FFT style, a line that looks like a heading but is not on a heading style (v2.10.7: it is missing from the TOC — put the cursor in it and press its heading key), a caption away from its table, a table inside a table. JP: the 38-line grid, "MS Mincho" font names, leftover Chinese fonts.
- **Japanese files, reference list** (v2.10.9): a warning when journal entries are not in the ICMJE (Vancouver) form — "Authors. Title. Journal. Year;Volume(Issue):Pages.", first six authors then "et al.". The check only reports; the list is rewritten at the translation stage (Regulatory Translator), as tracked changes — FFT does not rewrite a list (v2.12.0). A journal entry carries no DOI or web address (the partner's request, v2.12.1); an address left in any other entry is a warning of its own.
- **Caption bookmark names** (v2.10.10): a warning when captions were renumbered and a caption's hidden bookmark still carries its old number. The links are right; only a link you hover shows the old number (on the 2.7.6, the link to 表 2.7.6.8-2 showed FFT_Tab_2_7_6_7_2). The tool team's script renames the bookmarks; nothing visible changes.
- **Section references, colours, figure captions** (v2.11.0). New warnings: a section reference in a Japanese file that is not in the partner's form (see 3.3 Link Sections above; table cells are read too; since v2.12.0 FFT lists it and the words are written at the translation stage), or a section of this document with no link on its number; text in blue with no link behind it (all regions; the M + number of a Japanese [M…] reference is the one exception); an author–year citation that names an entry of the reference list but is typed text; a figure caption above its figure or behind its source / note lines (a warning in Japanese files); a link whose target is text inside a tracked insertion (after a Reject the link points at nothing); a link whose target holds only text deleted with Track Changes (v2.12.1: after an Accept the link points at nothing — seen on two reference entries that had been rewritten); a reference to the document's own appendix that is not a link, or that carries the document's number in front (v2.12.1: 「付録1」 alone, linked to the appendix heading; the tool team's script makes the link, the pane does not yet); bold set by hand on a heading (the 目次 copies it).
- **Table and figure numbers in the text** (v2.10.11): a warning when a number such as "Table 2.7.4-5" / 「表 2.7.4-5」 is typed text and not a link. Every place is listed. Run **3.3 Link Mentions**: a link follows its table when tables are renumbered, a typed number does not. If a caption label was copied into a sentence, the check reports that sentence as a caption — type the number over the copied one, then run 3.3.
- **A reference written twice** (v2.10.12): an error when a number stands twice in a row in a sentence, such as "Table 11-9Table 11-9". Delete the typed copy and keep the link. The check now also reads the numbering of a study report ("Table 11-9") and of a general document ("Table 12"). In a US file whose captions are numbered by chapter ("Figure 11-2"), a plain "Figure 2" left in the text is a warning (v2.10.13): it still carries the number from before the captions were renumbered.
- **Pictures Word may not show** (v2.10.11): a warning for a picture that is in the file but may not be seen — cut by a line or a table row of exact height, larger than the page, behind the text, off the page, or hidden. Each place gives the section, the nearest caption and the numbers, and says what to do (usually Line spacing: Single, or Row height: At least).
- **File before formatting** (optional): add the file as it was before FFT and the body text, every table cell, the pictures and the footnotes are compared. Pictures are compared as they are PLACED in the file (v2.10.11): one taken out of a table cell is reported with the place it had, and two that changed places are reported as well (v2.10.12). Typography edits of 2.5 show up there, as they should; anything else should not.
- Places are named by section heading and the paragraph's first words: search for the words in Word (Ctrl+F).
- Fix, save, run the check again. JP: run **Page grid & tables** first, then the check.
- What it cannot see: whether a link points at the RIGHT table, and anything a reader must judge.

Once the check is clean the document is ready for final QC and submission export (eCTD / PDF).

## Region Quick Reference

| | US | EU | JP |
|---|---|---|---|
| Documents | CTD Modules 1–3, USPI, General / SOP | SmPC, General / SOP | CTD Module 2, Module 1 → 1.6 labels, General |
| Page | Letter | A4, EMA QRD margins | A4, 25 mm margins, 38 lines per page |
| Fonts | Times New Roman 12 pt | Times New Roman 11 pt (SmPC) | Times New Roman + ＭＳ 明朝 / ゴシック 10.5 pt |
| Captions | Table 2.5-1 (bold) | Table 1: | 表 2.5-1. (not bold) |
| Heading numbers | Auto; USPI typed (FDA PLR) | Typed (EMA QRD) | Auto; 1.6 labels typed |
| 2.3 Normalize Symbols | Yes | Yes | Disabled |
| 2.4 Clean CN Fonts | — | — | Yes |
| 2.5 Typography | Italics + subscripts | Italics + subscripts | + CD signs plain, table text black |
| After the pane | — | — | jp_finalize.py |

## JP Workflow End to End
![43](/fft_user_guide/images/43.png)

1. **Translate first, format last.** Run FFT on the final Japanese text. If the English was formatted with FFT (US) before translation, keep it that way: Step 1 under JP takes the US styles over (v2.8.0, see the Submit tips under Step 1).
2. **Step 1**: Region JP → Module 2 → the module (or General → regular_1). Type the product name. Submit. FFT sets A4, 25 mm margins and the "Version: Date:" header. Heading sizes follow the number's depth (v2.7.0): in a three-part module (2.6.1, 2.6.2, 2.6.3, 2.7.x) the heading styles come one step smaller than in 2.4 — 12 pt not bold / 11.5 / 11 / 10.5 — so "2.6.2.1" looks like "2.4.2.1"; the result line under Submit says which ladder was set. Step 1 also prints a **Font names** line: on a non-Japanese Windows, Word stores ＭＳ 明朝 / ＭＳ ゴシック as "MS Mincho" / "MS Gothic" — the FFT Script step (row 9 below) writes the Japanese names back.
3. **Step 2**: 2.1 walk the paragraphs → 2.2 tables (run it or skip it — see **Tables: two ways** below) → 2.4 Clean CN Fonts → 2.5 Typography.
4. **Step 3**: 3.1 Highlights → 3.2 Bookmarks → 3.3 Link Mentions and Link Sections → 3.1 again → 3.4 目次.
5. **Page grid & tables script**: open **binltools.com/fft/script.html** (FFT Script), sign in with your FFT account, choose **JP** then **Page grid & tables**, drop the file — or all the modules of a round at once, the options apply to every file — and click **Run**. Each result downloads by itself (the browser asks once to allow several downloads) and the page scrolls to the log, one block per file. (Locally with Python: `python jp_finalize.py FILE.docx`.)

**Before or after the pane?** Both work. Since the October 2026 training the partner runs it **first**, on the translated file: tick *略語一覧 table* and *All other tables to 10 pt*, run, then open the result in Word and start at Step 1 — Step 1 prints "Line grid: 38 lines kept in all N section(s)" so you know the grid survived. Run the script **once more after the 目次** only if the caption fonts need the fix (row 2 below), with both table boxes **unticked**, so the 9 / 8 pt exceptions you made by hand stay.

It does what a Word add-in cannot. It writes `FILE_final.docx` next to the input (`--in-place` overwrites and keeps a .bak).

#### What the finishing script changes

| # | Change | Where | Default |
|---|---|---|---|
| 1 | Page grid: 38 lines per page (行数だけを指定する), written into every section. The source's own grid settings on mid-document section breaks are replaced. | Whole document | Always |
| 2 | Caption prefixes (表 2.4-1, 図 2.4-1): the 表 / 図 character loses a directly applied Japanese font so the caption style's ＭＳ 明朝 applies. | Captions only | Always (untick *Page grid only* to skip) |
| 3 | Greek letters and symbols (μ, α, ≥, →, ∞ …) are shown in Times New Roman instead of the Japanese font. | Body text only | Always (tick *Keep East Asian hints* to skip) |
| 4 | The same Greek/symbol font change inside tables. | Tables | **Only with *Also change tables*** |
| 5 | 略語一覧 table set to 10.5 pt, single spacing, rows aligned to the line grid; every other table is pinned off the grid, so only this table changes. Found by its FFT heading, or — on a file that has not been through the pane — by the 略語…一覧 heading directly above it. | 略語一覧 table (grid setting: all tables) | **Only with *略語一覧 table*** |
| 6 | Every other table's text set to one size (default 10 pt): every cell, header rows and notes inside the table included. Only the size changes; fonts, spacing, alignment and row heights stay. Make the 9 / 8 pt exceptions afterwards, by hand or with 2.2 Custom. | All tables except 略語一覧 | **Only with *All other tables to N pt*** |
| 7 | Any other change to tables — font, spacing, alignment, row height. | — | **Never** |
| 8 | Built-in Normal style set to 10.5 pt. | Styles | Only with the 44 chars × 38 lines grid |
| 9 | 目次 / 表一覧 / 図一覧 entries that sit on Word's plain TOC styles (a list updated outside FFT, e.g. Word's own *Update Table*) are moved to the FFT JP styles: 10.5 pt, blue, hanging indents. Every entry also loses the fonts the field copied from the headings (SimSun numbers, 游明朝 words, Calibri Latin), so Times New Roman / ＭＳ 明朝 show. The entries' text is not changed. | 目次, 表一覧, 図一覧 | Always |
| 9 | Japanese font names: every "MS Mincho" / "MS Gothic" (the English names Word writes on a non-Japanese Windows, on import and on every save) becomes ＭＳ 明朝 / ＭＳ ゴシック, font table included. A reviewer's Word that cannot find the English name falls back to another font (Yu Gothic) — this is what the partner saw on the 2.6.2 TOC. The PDF is unaffected; only .docx reviewers are. | Styles, text, headers, footers | Always (untick *Japanese font names* to skip) |
| 10 | Word's own contents styles ("toc 1–6", "table of figures") get the definition of the FFT JP entry styles: ＭＳ 明朝, 10.5 pt, blue, the FFT indents — and are created when the file does not have them yet (Word would otherwise make its own at the next update). Word rebuilds the entries on these styles every time you update the 目次, 表一覧 or 図一覧; in a translated file they had no Japanese font and the entries came back in SimSun or Microsoft YaHei. After this, an update in Word keeps the look (v2.8.10). | Styles | Always, in a file that has the FFT JP styles |
| 11 | Heading levels as the partner's template (v2.9.0): the module is read from the heading numbers; FFT JP Heading 1–5 get the Word level that equals the number of parts (2.6.3 = level 3, 2.6.3.1 = level 4 …), 略語一覧 the module's level, the 目次 / 表一覧 / 図一覧 titles level 1; the heading list gets the partner's hanging indents for that depth; the FFT JP 目次 entry styles get the partner's indents (TOC5 / TOC6 added where missing); the 目次 field lists six levels; punctuation compression on and Japanese set as the East Asian language. Update the 目次 in Word once afterwards to see the new entries. No text changes. | Styles, heading list, 目次 field, document settings | Always, in a file that has the FFT JP styles |

The script never adds, deletes or reorders text.

#### Tables: two ways

Decide once per document, before Step 2, and keep to the same column through the finishing script.

| | A · Tables stay as they are | B · Tables get the FFT format |
|---|---|---|
| **When** | The tables are already laid out the way the receiver wants — typically the same layout as the English source | The tables need formatting: newly translated, pasted from another source, or inconsistent with each other |
| **2.2 Table Cells** | Skip | **Format whole table** on every table with Table type **Standard**, the **略語一覧** preset on that one (manual mode for unusual ones) |
| **2.5 Typography** | Run. It still sets italics and subscripts inside tables; no word changes | Run, after 2.2 |
| **Page grid & tables script** | both table boxes **unticked** — every table stays byte-for-byte as in the input | *略語一覧 table* **ticked**, and *All other tables to 10 pt* when the script runs before the pane (rows 4–6 above) |

- The two steps in a column belong together: the approved look for B needs both 2.2 and the ticks.
- Script first, then 2.2 on the 略語一覧 table? That first 2.2 pass resets the table's grid alignment — run the script once more at the end with only *略語一覧 table* ticked.
- Not sure which one applies? Ask whoever receives the file before you start.
- Applied a Word table style afterwards (Table Design)? It resets the cell alignment and the repeating header row — run 2.2 on that table again.

**Tell the partner what was done:** the log ends with a numbered **What changed** list for that file (counts included). Paste it into the delivery e-mail.


### JP 1.6 — Translated Foreign Labels
Japanese translations of the EU SmPC, US PI or NMPA label are filed under JP Module 1 → 1.6. Their section numbers are FDA's / EMA's / NMPA's own, with gaps, so they stay typed:
- Keys 1–3 restyle the heading without numbering it; T / F apply the caption style only.
- Step 1 leaves page size, margins, header and footer as in the source.
- The bulk formatting of a whole label is done before the pane pass: **binltools.com/fft/script.html** → JP → **Label format** (label: detect / EU SmPC / US PI / NMPA), then Step 1 → 2.5 → 3.1 in the pane. The final page set-up for M2.4 (A4, 25 mm, equal columns) is done by the tool team on request. Contact RA before formatting a label.

## Good to Know
- **Work on a local copy**: download the file from SharePoint and open it with AutoSave off before Step 1. A document open from the SharePoint site is merged by co-authoring while FFT works, and such a merge once dropped the heading list (October 2026).
- **Sign-in**: once per computer. The pane shows your e-mail at the top; Settings → Sign out on a shared PC.
- **Track Changes**: Step 1 switches it off. 2.3, 2.4, 2.5 and 3.3 switch it on and leave it on. 2.5 and Link Sections themselves change no word (v2.12.0).
- **Formatting is not tracked**: italics, subscripts and colours made by 2.5 do not show as revisions. Read the list under the button.
- **Text boxes** are not reached by 2.5. Fix them by hand.
- **Pane looks old after an update**: check the build stamp, then FAQ #1.
- **Style will not apply**: Ctrl + Space in the document, then the key again.
- **"Heading number typed as … but numbered …" after a heading key**: the number you typed differs from the automatic one. Check the level, then delete the typed number by hand. A caption key always removes the typed label and the toast reports a changed number.
- **The arrow keys stop inside a table**: fixed in v2.8.6 — a table is crossed in one step whatever its size. If it still happens, click the paragraph after the table and go on.

## Version History
- **v2.12.1** (Dec 29, 2026) — **Document check and the tool team's Japanese script; nothing changed in the pane.** A reference to the document's own appendix reads 「付録1」 alone and becomes a link to the appendix heading (script); the check warns when it is typed text or carries the document's number in front. Japanese reference lists carry no DOI or web address, as the partner asked: the check warns when one is left. New warning: a link whose target holds only text deleted with Track Changes — the link would point at nothing once the deletion is accepted. Text on a hyperlink style whose colour was set back to automatic is no longer reported as blue.
- **v2.12.0** (Dec 29, 2026) — **FFT changes the look, never a word.** **2.5 Scientific Typography** sets italics and subscripts (JP also: the sign after CD4 / CD8 plain, table text black, a count of semicolons) and no longer rewrites citations, ranges, units, "ug" or Greek letters. **3.3 Link Sections** (JP) gives the link and the colours to a section reference that is in the partner's form; one typed in another form is left as typed and listed with the form it should read. Japanese reference lists are no longer rewritten by an FFT script. All of these are changes to the words: they are made at the translation stage (the Regulatory Translator), where they are checked against the source. A file sent for formatting only keeps its words. Settings: the **Speed (beta)** switch is gone (the rules it ran have left the pane). The Document check still reports a reference list or a section reference that is not in the form. US and EU files: 2.5 and Link Sections work as before.
- **v2.11.0** (Dec 21, 2026) — **Japanese section references follow the partner's confirmed form.** A section of the document itself stays "2.7.3.4.1項" and its number becomes a blue link; another document of Modules 1–3 is written [M2.7.2.3.2.3.1] with M and the number in blue and the brackets in black; a document of Module 4 or 5 is written M5.3.5.1 in black without brackets. **3.3 Link Sections** writes this in running text (tracked); table cells are counted, listed by the Document check and written by the tool team's script as tracked changes. **Figure captions** in Japanese files stand directly under the figure, in front of source and note lines. **Document check**: new warnings for section references not in the form, blue text without a link, author–year citations that are not links, figure captions above their figure, links into tracked insertions, hand-set bold on a heading. US and EU files: Link Sections is unchanged.
- **v2.10.15** (Dec 16, 2026) — **Automatic formatting run by the tool team** (US files): words that a reviewer deleted with Track Changes right behind a table or figure number now stay in the file as a deletion, so Reject brings them back. Before, they disappeared while the visible text was right. Nothing changed in the pane.
- **v2.10.14** (Dec 15, 2026) — **Automatic formatting run by the tool team** (US and Japanese files): the page numbers in the table of contents and the lists of tables and figures are now set as the very last step and compared with the printed pages. Before, they could be one to three pages off. Nothing changed in the pane: after your own edits, use 3.4 or Update All Fields as before.
- **v2.10.13** (Dec 15, 2026) — **Document check** (FFT Script page): in a US file whose captions are numbered by chapter ("Figure 11-2"), a plain "Figure 2" left in the text is now a warning; headings deeper than level 5 that the table of contents lists no longer make it look out of date; a heading that prints without its number, because the line in front of it has a hidden paragraph mark, is a warning. Nothing changed in the pane.
- **v2.10.12** (Dec 15, 2026) — **Document check** (FFT Script page): reads the table and figure numbers of a study report ("Table 11-9") and of a general document ("Table 12"), so typed numbers that are not links are found there too; a reference written twice in a row is an error; with the file before formatting, two pictures that changed places are an error. Nothing changed in the pane.
- **v2.10.11** (Dec 14, 2026) — **Document check**: a table or figure number typed in the text and not linked is now a warning with every place listed (run 3.3 Link Mentions); new warnings for pictures Word may not show (cut by an exact line or row height, larger than the page, behind the text, off the page, hidden); with the file before formatting, pictures are compared as placed in the file. **Pictures in the text flow**: the single line spacing that keeps a picture from being cut is now also set when Step 1 runs with Load Template off and after a style key on the paragraph that holds the picture. Pictures in table cells are not changed; the check names them.
- **v2.10.10** (Dec 7, 2026) — **Document check**: a new warning when caption bookmarks still carry the number they had before the captions were renumbered. Seen on the 2.7.6 after a new section was inserted: hovering the link to 表 2.7.6.8-2 showed FFT_Tab_2_7_6_7_2. The links themselves were right. The tool team renames such bookmarks with a script; nothing visible changes in the file.
- **v2.10.9** (Dec 7, 2026) — Reference lists in Japanese modules follow ICMJE (Vancouver), as the partner confirmed. **3.2 Bookmarks and the 2.5 citation rule** read an entry's publication year: in this form the year comes after the title, so a title that itself contains a year ("… in China, 2013.") no longer gives the entry the wrong bookmark. **2.5 no longer colours the Japanese reference list blue** — only a link is blue; a list that is already blue is left as it is. **Document check (JP)** warns when journal entries are not in the ICMJE form. The list itself is brought to the form by a script the tool team runs (tracked changes with comments; a journal entry cited nowhere in the text is proposed for deletion); the pane never rewrites a list. Nothing to re-run on files already delivered.
- **v2.10.8** (Dec 1, 2026) — Only a live link is blue. In Japanese files Link Sections no longer colours a citation of another module: "2.7.2" still becomes "M2.7.2", in the same colour as the text around it, because this file holds no link to that module. Links inside the document (sections, tables, figures, references) stay blue. US and EU are unchanged. Files formatted before keep their blue citations.
- **v2.10.7** (Dec 1, 2026) — Link Sections only touches real CTD sections. A number that merely looks like one — "3.2.2.1項" in a sentence taken from another document, "Table 3.2.3" of a study report — is left as typed and named in the result (before, it could be written as "M3.2.2.1" in blue). All regions. Document check: a new warning for a line that looks like a heading but is not on a heading style (a heading number typed at its start, or a number from the heading list on a body paragraph); such a line is missing from the TOC until you press its heading key.
- **v2.10.6** (Nov 30, 2026) — 3.4 no longer records the TOC, the table list and the figure list as tracked changes. If Track Changes is on, FFT pauses it while it builds the lists and then puts your setting back. The rule is now simple: structure (Step 1, 3.4) is not tracked, content (2.2–2.5, 3.3) is. The style keys work as before.
- **v2.10.5** (Nov 30, 2026) — The sections no longer get in each other's way. Do Step 1 first: the keys start after **Submit** (file already formatted? switch **Load Template** off, then Submit — the file is not changed). Keys run one at a time in the order pressed; if the pane says it is still working, wait a moment. 2.5 no longer changes a figure panel such as 「図 2.4-2A」 and can be run twice without doubling text. Link Sections removes only the 項 and no longer writes "M" twice. Update All Fields leaves tables alone, keeps the text of a reference whose target is gone (and names it), and the contents lists keep the FFT look. 3.2 Bookmarks: every reference entry gets its own bookmark — if your list has Japanese-language entries, run 3.2 once more. The sections follow the region of the last Step 1 Submit.
- **v2.10.4** (Nov 30, 2026) — Heading keys keep the other headings' numbers. On some files (headings numbered by a script, not by the keys) the first heading key of a Word session took the number off every other heading. Now the key leaves a correct number list alone, and if a heading does lose its number the key puts it back and tells you ("Heading numbers kept — N heading(s) pinned to the list"). Also: a style key pressed with only the cursor in a paragraph formats that paragraph — no need to select it first; an empty paragraph is left alone. Step 1 **Submit** with no module chosen no longer clears the module.
- **v2.10.3** (Nov 30, 2026) — The FFT Script page from the pane: every message that names the FFT Script page carries a link to it (it opens on the right script and region), the Step 1 result lines too, and Settings → About has an **FFT Script** button. A message with the link stays at least 10 seconds; no message disappears while the pointer is on it.
- **v2.10.2** (Nov 30, 2026) — Heading numbers on General documents (protocol, ICF). When a source brings many lists of its own, Word cuts the link between the FFT Heading styles and their number list at Step 1, and the heading keys numbered nothing. Step 1 now reports "Heading list: linked" or "dropped"; the first heading key rebuilds the list and numbers the headings already tagged; the FFT Script page's **Heading list repair** accepts `regular_1`, `regular_1.0` and `SOP` and restores the link inside the file. A document whose list survived is not touched.
- **v2.10.1** (Nov 24, 2026) — Key **E** (Table Note) keeps the list a note is on: numbered notes under a table ("1. …", "2. …") and bulleted ones keep their numbers and bullets when tagged. To start a table's notes at 1 again, right-click the first note → Restart at 1; to take a note off its list, use Word's numbering button.
- **v2.10.0** (Nov 24, 2026) — **Document check**: a new card on the FFT Script page for US, EU and JP, and a closing step **3.5 Check and Finish** in the pane that opens it. It reads a finished file, changes nothing, and reports errors, warnings and what passed (captions, links, 目次 and lists, leftovers, FFT styles, tables; JP grid and fonts), with an optional comparison against the file before formatting. 2.5 Scientific Typography now ends its result with the time it took and its slowest steps. Settings → Speed (beta): **Fast 2.5 text rules**, the same edits in batches, off by default.
- **v2.9.3** (Nov 24, 2026) — Links to tables and figures stay with their table. Each caption keeps one hidden anchor for its links; adding a table and running 3.3 again no longer moves the earlier links to another table, and pressing T / F again on a caption no longer breaks the links to it ("Error! Reference source not found"). The steps are unchanged: 3.2 Bookmarks, then 3.3. 2.7.5 Literature References added to the US module list.
- **v2.9.2** (Nov 24, 2026) — Captions in Module 2.7.6 number per study, as the partner's 2.7.6 template: 表 2.7.6.5-1, 表 2.7.6.5-2 … 表 2.7.6.6-1 (US: Table 2.7.6.5-1). The T / F keys take the study number from the nearest numbered heading above the caption; each study starts at 1, and every caption key re-checks the whole document so a caption added before a study's first table takes number 1 (a file with two "-1" captions is healed by pressing the key on either). Step 1 on a US-formatted 2.7.6 rebuilds the captions the same way. Module 2.7.6 is now in the US module list. Other modules are unchanged.
- **v2.9.1** (Nov 17, 2026) — One citation form for Japanese section references (partner comment on the 2.7.3, Nov 12; RA decision Nov 17). Link Sections writes every reference to a numbered section as "M" + the full number — M2.7.3.4.1, M2.7.2.3.2.3.1 — without brackets; a typed "M2.7.2の3.2.3.1項" becomes M2.7.2.3.2.3.1 and "2.7.3.4.1項" becomes M2.7.3.4.1 (tracked); a section of the open document gets its "M" and the live link; "M2.6の2.6.2項" collapses to M2.6.2. Brackets already in a file are left until the partner decides. Same rules in the Script page's Japanese pass.
- **v2.9.0** (Nov 17, 2026) — Japanese headings and 目次 follow the partner's own template (their 2.7.6, received Nov 16). **Heading levels**: a heading's level in Word is now the number of parts in its number — "2.5" is level 2, "2.6.3" level 3, "2.6.3.1" level 4 — as in the partner's template, so a 目次 built or updated anywhere (FFT, Word's own update, the partner's Word) gives the same picture. The style names are unchanged: FFT JP Heading 1 is still the module title, key 1. Step 1 writes the levels, the hanging indents and the 6 pt spacing from level 6 for the module you chose. **目次 with six levels** (the partner asked for "6 levels" on Nov 12): the field lists down to the sixth part (2.5.1.1.1.1, 2.6.3.1.1.1); six entry styles with the partner's indents and 6 mm right indent; the 目次 / 表一覧 / 図一覧 titles at level 1, flush left; 略語一覧 at the module title's level. **Two faults of the 目次 key fixed**: on a Japanese-language Word the entries are called 「目次 2」 and FFT, matching the English name, left them unstyled and then restyled them as one block (the partner's 2.6.3 / 2.6.5 / 2.6.7); entries are now recognised by Word's built-in style identity. The two blank paragraphs the key inserts took the heading style of the paragraph under the cursor and appeared as "2.6.3 1" entries; they are body text now. A contents field already in the document is named in the result (it is not removed). **Table styles 10.5 pt** as the partner's; the Script page option for one size on all tables stays. **Page grid & tables script**: row 11 above — levels, indents, 目次 styles and settings on any file, so earlier deliveries can be brought to the new set-up by the script alone. Older documents: re-run Step 1, delete the 目次, add it again (or run the script and update the 目次 in Word).
- **v2.8.13** (Nov 12, 2026) — FFT Script page. Every script card now lists what changes in the file, one line per change (page grid, tables, fonts, headings), in place of a paragraph, each with one example; the *Label page → M2.4* card is gone (it served the label files only; the tool team runs it on request). **Heading list repair**: the Module title fills in from the module number — the same title the pane writes into the page header (JP: the MHLW title, 2.7.4 → 臨床的安全性; US: 2.7.4 → Summary of Clinical Safety); edit it or clear it to add none. The title is inserted only when the file has no title line: a file that already starts with its Heading 1 is left as it is (before, a title typed in the box was added a second time). JP page header for 2.3.S / 2.3.P / 2.3.A / 2.3.R: now 原薬 / 製剤 / その他 / 各極の要求資料 as the MHLW notification heads them (the module title 品質に関する概括資料 is no longer repeated) — re-run Step 1 on such a file to update its header. **Label format** no longer paints cyan on the paragraphs it cannot place: they are listed in the log on the Script page, nothing in the file is marked (FFT never highlights original content). No other change in the pane.
- **v2.8.12** (Nov 11, 2026) — Page header on A4 paper stays on one line. An ICF on A4 came out with a three-line header: the header lines carried a plain tab aimed at a stop set for Letter paper, which on A4 ran past the margin and broke the line. The header templates now carry the margin-aligned tab alone (every region); Letter files were never affected. Re-run Step 1 on an A4 document whose header wrapped. Also: the Step 1 header boxes for general documents (regular_1, regular_1.0, SOP) show grey hints — Study no. · File name · Version: Date: Month DD, YYYY — instead of preset text such as "Study Number"; you type each one, an empty box writes nothing. A protocol runs as regular_1 and an ICF as regular_1.0; the separate Protocol / ICF entries are gone. CTD modules are unchanged; their company and drug-name boxes show grey hints when empty.
- **v2.8.11** (Nov 11, 2026) — 2.3 Normalize Symbols keeps your formatting. The pass rewrote every paragraph that held a full-width symbol, and the rewrite dropped the paragraph's sub- and superscripts, links and field codes (a PK table: C<sub>max</sub> became Cmax). Now each symbol is replaced on its own, in its own place; nothing around it changes. Table cells are included. Ran 2.3 on a file before this version? Reject that run's tracked changes and run it again. Also: 2.5 Scientific Typography names the step it is on in the running bar ("2.5 · 3/14 PK subscripts"), so a long pass no longer looks stuck.
- **v2.8.10** (Nov 6, 2026) — A 目次 updated in Word keeps the FFT fonts. On the 2.5 臨床に関する概括評価 the entry fonts changed after the 目次 was regenerated in Word (Japanese text in SimSun, one heading in Microsoft YaHei): Word rebuilds the entries on its own contents styles, which had no Japanese font in a translated English source, picks a fallback font and writes it onto the text. The **Page grid & tables** script now gives those built-in styles the FFT definition, so *Update entire table* no longer changes the look. Order unchanged: update the 目次 first, run the script last — it also restores the Japanese font names that Word renames on every save. No change in the pane.
- **v2.8.9** (Oct 30, 2026) — Large-figure files. Step 1, 2.4 Clean CN Fonts and 3.1 Highlights each read the whole document in one piece, and that piece carries every picture: on the 2.3.S (176 pages, 79 figures, one 43 MB vector drawing) Step 1 stalled for minutes. Step 1 now checks the figures directly; 2.4 and 3.1 read the document in chunks that skip the figure paragraphs. Files with small pictures see no difference. Word itself still slows down around very large vector figures — see FAQ #15.
- **v2.8.8** (Oct 30, 2026) — JP adoption of a US-formatted file: the body text now lands on FFT JP Normal (key x, with the first-line indent), the JP default, instead of FFT JP Normal 2 (key c). Re-run Step 1 on a translated file formatted since 2.8.0 to get it; paragraphs that must not indent get key c by hand.
- **v2.8.7** (Oct 30, 2026) — JP figures. On a long translated module (2.3.S, 71 figures) every inline picture showed as a one-line strip after Step 1: the FFT JP body styles use an exact line height and Word clips an inline picture to it. Step 1 now gives each paragraph that holds an inline picture single line spacing (result line "Figures: …"); the FFT Script *Page grid & tables* step does the same and lists it under "What changed". Floating pictures and table cells are left as they are.
- **v2.8.6** (Oct 30, 2026) — FFT no longer highlights anything. Where it used to turn text cyan for 3.1 (a typed heading number that differs from the automatic one, a citation group 2.5 cannot rewrite safely, a mention 3.3 cannot link), it now leaves the text as typed and names the case in the pane: the heading key's warning, the list under 2.5, the 3.3 result message. 3.1 Highlights lists your own and reviewers' marks only. Keyboard walk (→ / ←): a table is crossed in one step — a large study table used to leave the walk standing in a cell, so the next key styled that cell. Paragraphs that are only a picture are skipped as well. Heading keys on a file whose heading list had to be rebuilt: the first key 1 came back "2.7.4.1" instead of "2.7.4" and needed a second press; the rebuild now checks every heading's level after it and corrects it.
- **v2.8.5** (Oct 30, 2026) — Heading numbers on a translated 2.7.x file. Step 1 of a source that brings its own heading ladder (GlobalSubmit C-Heading styles: 2.7.2, 2.7.4) keeps the template's bullet and number lists but drops the heading list, AutoSave or not; the earlier rebuild was dropped the same way. Now the heading key builds the list inside the document with Word's own list commands and names the reason if it still cannot; Step 1 ends with "Heading list: linked" or "Heading list: Word dropped it during the import — the first heading key rebuilds it"; the Script page's **Heading list repair** builds the ladder from the template when the file has none (choose whether the source's heading 1 is the module title or the first section, and a module title to insert), links the styles and puts every heading on it. FAQ 12 updated.
- **v2.8.4** (Oct 29, 2026) — 3.3 Link Mentions leaves a mention alone when it is already a live link from the English source. v2.8.3 linked such mentions a second time and put the new link inside the old one; Word showed the right text, but an "update fields" would have dropped the inner link. If you ran 3.3 with v2.8.3 on a file that already had links, ask RA to run the repair on the file.
- **v2.8.3** (Oct 29, 2026) — 3.3 Link Mentions no longer freezes Word on a document whose table or figure mentions are already live links from the English source (a file formatted in the US, then translated, keeps them). On the 2.3.A Word stopped responding and had to be closed. The search pattern asked for one character after the number; at the end of a link's text that character is Word's field mark, and Word kept returning an empty match in the same place. The pattern now takes the whole number and needs nothing after it. Mentions that are already links are skipped as before.
- **v2.8.2** (Oct 29, 2026) — 2.4 Clean CN Fonts reads the document once and rewrites only the paragraphs that carry a leftover font: a 6,600-paragraph 2.3.P took twenty minutes and now takes well under one. It also no longer removes a run's East Asian language tag, which the old check mistook for a font. 2.5 Scientific Typography (JP): the check that turns stray blue table text black reads the cells in batches instead of one by one, so 2.5 finishes minutes sooner on table-heavy modules; no rule changed.
- **v2.8.1** (Oct 29, 2026) — Caption keys can be pressed again on a caption that already has its live number: the old label, number and separator are removed first, so nothing stacks ("表 2.3.P-2. 3.P-3. Title" used to appear on a re-press). A typed label whose module has a letter ("Table 2.3.P-3") is now removed whole.
- **v2.8.0** (Oct 29, 2026) — Step 1 under JP adopts a file that was formatted with FFT (US) before translation: headings, body text, bullets, table cells and notes move to the JP styles, the headings are numbered from the module, and every caption with a live number ("Table 2.3.P-1" or a typed "表1") is rebuilt as `表 2.3.P-1. Title` (FAQ 14). Fixed: on such a file the JP headings counted "1", "1.1" instead of "2.3.P", "2.3.P.1", because the module number had been written onto the US heading list; it now always goes to the list of the chosen region. Re-run Step 1 on a translated file formatted earlier.
- **v2.7.9** (Oct 26, 2026) — 3.3 Link Mentions links a citation whose surname has a hyphen or a space ("Lazar-Molnar et al. 2008" → the `Lazar_Molnar_2008` entry). Since v2.7.2 the bookmark was right but the match never fired, so such citations stayed black (found in a partner review of 2.6.6). Re-run 3.3 on a document formatted earlier.
- **v2.7.8** (Oct 26, 2026) — 3.2 and the 2.5 reference index take a standalone year from each reference entry, never the digits inside a trial name ("Hong S … GEM20110714 … (2021)" used to become Hong_2011). 2.5 keeps the initial before "et al." when two entries share a surname and year ("Yang Y et al. 2021" / "Yang H et al. 2021").
- **v2.7.7** (Oct 26, 2026) — Heading keys remove the typed number after the automatic one is attached (it stayed when the heading list had to be rebuilt) and also a number typed without dots ("27313" under 2.7.3.1.3). 2.5 citations: a group that occurs twice in one paragraph is no longer doubled; initials before "et al." are dropped ("Kodama H et al. 2024" → "Kodama et al. 2024"). 3.2 verifies its bookmarks and reports any that did not take; 3.3 says "run 3.2 first" when the document has none.
- **v2.7.6** (Oct 21, 2026) — Step 1: the Region / Category / Module boxes open their list on a direct click again (a quick click used to pick the entry under the pointer; only the arrow worked).
- **v2.7.5** (Oct 20, 2026) — Heading keys: a typed number that is the tail of the automatic one ("3.2" under 2.7.2.3.2, "4" under 2.7.2.4, a source numbered inside its module) is removed like an exact match; any other mismatch still turns cyan. FFT Script *Page grid & tables*: row 9 now covers the 表一覧 / 図一覧 too and drops the fonts the field copied from the headings.
- **v2.7.4** (Oct 20, 2026) — 2.5 citations (JP): "Surname et al." for every paper with two or more authors; the two-author form "Zou and Chen 2008" is gone (partner rule). FFT Script *Page grid & tables*: a 目次 that was updated outside FFT and sits on Word's plain TOC styles is moved to the FFT JP TOC styles (row 9 in the table above). Reference lists: the partner wants every author named — an entry that arrived abbreviated from EndNote ("Curiel TJ, W. S., et al.") has to be completed by hand from the paper; FFT cannot.
- **v2.7.3** (Oct 19, 2026) — FFT Script, new script **Heading list repair** (JP and US): when the heading keys apply the style but no number appears and the pane says "Heading list could not be rebuilt", run the file through it with the module number from Step 1; the FFT Heading styles are linked to the number ladder again (FAQ 12). The pane's own rebuild now tries twice and names the reason in the message. Cause, both times it happened: the file was open from a OneDrive / SharePoint folder with AutoSave on, and Word's merge dropped the list behind the styles.
- **v2.7.2** (Oct 19, 2026) — 3.2 Bookmarks drops accents from the author's name ("Lázár-Molnár" → `Lazar_Molnar_2008`), so 3.3 Link Mentions can link the citation "Lazar-Molnar et al. 2008" (it used to produce `L_z_r_Moln_r_2008`, which never matched). 3.2 also removes bookmarks from the old naming without an underscore ("Petroff2003") that a re-run left behind; nothing links to them. See **Linking a citation by hand** under 3.3 for the one case FFT cannot solve: a surname misspelt in the reference list.
- **v2.7.1** (Oct 19, 2026) — 2.5 citations (JP): when the reference entry itself ends in "et al." (an EndNote export such as "Curiel TJ, W. S., et. al. (2003)"), the paper counts as having many authors and the citation becomes "Curiel et al. 2003"; the 2.4 used to get "Curiel 2003". No other change for users.
- **v2.7.0** (Oct 19, 2026) — Partner round 8 on 2.2 / 2.4 / 2.6.1 / 2.6.2 / 2.6.3. JP heading sizes follow the number's depth: in a three-part module (2.6.x) Step 1 sets the heading styles one step smaller than in 2.4 (12 pt not bold / 11.5 / 11 / 10.5), so "2.6.2.1" looks like "2.4.2.1"; re-run Step 1 on an older 2.6.x document to get it. FFT Script, new option **Japanese font names** (on by default): writes ＭＳ 明朝 / ＭＳ ゴシック back where Word on a non-Japanese Windows had saved "MS Mincho" / "MS Gothic" — the partner's Word showed the 2.6.2 TOC in Yu Gothic; Step 1 now prints a Font names line so you know a file needs the script. Link Sections keeps a typed M ("M2.6.6" → [M2.6.6]; it used to produce M[M2.6.6]). 2.5 JP: the sign after CD4 / CD8 / CD3 / CD95 is set plain, and "ug/mL" typed for µ becomes µg/mL.
- **v2.6.9** (Oct 16, 2026) — → / ← keys: on a paragraph whose cross-reference field begins in the paragraph above (a translation-tool artefact), Word pulled the selection back over the paragraph mark and → kept landing on the same paragraph. The walk now starts from the far edge of the selection and steps over anything it still covers.
- **v2.6.8** (Oct 16, 2026) — Heading keys: when a document's FFT heading styles have lost their list (the style applied but no "2.7.2" appeared; a merge while the file was open from SharePoint dropped it), the key rebuilds the heading list and numbers every tagged heading, with the toast "Heading list rebuilt". Heading keys are faster on long documents: the list is found once per session instead of reading every paragraph on every key. The admin events log keeps failures only.
- **v2.6.7** (Oct 13, 2026) — Page header: v2.6.6 inserted the header texts once per section that shares the same header (the product name appeared three times). Fixed; re-run Step 1.
- **v2.6.6** (Oct 13, 2026) — Page header, second fix: v2.6.5's repair was silently ignored by Word, so the right-hand title still did not appear after Step 1. The header template now carries the margin-aligned tab itself and Step 1 only fills in the words, every region. Re-run Step 1 on an affected document.
- **v2.6.5** (Oct 13, 2026) — Page header: the right-hand title (module title, or your right-hand box) now ends on the right margin of every section, portrait and landscape, in every region. Since v2.1.15 it was positioned by a tab stop beyond the page edge, which Word never draws, so the title was missing on some documents and mid-page on landscape pages of older ones. Re-run Step 1 on an affected document; a JP file is also repaired by the page-grid script on the FFT Script page.
- **v2.6.4** (Oct 13, 2026) — Key 6 (NoNum Heading) is out of the TOC under JP as well; key A (Appendix Heading) is the unnumbered heading that is listed, so 略語及び略号一覧 is tagged with A. On a JP document formatted earlier, retag that heading, delete the 目次 and the lists, click Add TOC again. JP page header: the module title used to stop mid-page on landscape sections because the base template's header style kept a portrait-width tab; fixed in the template, and the page-grid script on the FFT Script page repairs older documents (style and header paragraphs).
- **v2.6.3** (Oct 13, 2026) — Caption keys also remove a plain typed label such as "表 2：" or "Table 1:" (no module number): in a 2.7.1 document it used to stay next to the new "表 2.7.1-2." and a second key press could not clean it. The label is now recognised by its word (表/Table, 図/Figure/Fig.), with or without a module number.
- **v2.6.2** (Oct 12, 2026) — Appendix headings are listed in the TOC: the TOC field names the style explicitly (Word ignored their outline level next to the style map). On a document whose TOC was built earlier, delete the TOC and the lists and click Add TOC again. Page header: the second line now sits on the right margin of a landscape A4 page as well (it used to stop 0.7 inch short); re-run Step 1 on a document formatted earlier.
- **v2.6.1** (Oct 12, 2026) — New key **A**, Appendix Heading: the NoNum Heading look (no number, same font) but included in the TOC, at level 1 under US/EU and like the NoNum Heading under JP. The bubble sits before NoNum Heading in 2.1. A document formatted before this version needs Step 1 run again to receive the style.
- **v2.6.0** (Oct 12, 2026) — List keys (b h u, v g y) do their formatting with Track Changes off and switch it back on afterwards, so Word no longer shows "56. 45. •" while an item moves from the source list to the FFT list; removing a typed marker is a text edit and stays tracked. Bubbles renamed Bulletpoint1–3 and Numbering1–3; the Highlight bubble is gone (Shift+H+H still works). 2.1 hint: click a paragraph, press N to navigate, apply a style.
- **v2.5.9** (Oct 12, 2026) — Numbering keys (v g y) no longer restart a list after a heading: a numbered item continues FFT's list. To start a section at 1, tag the whole list, then right-click its first item and choose Restart at 1. The automatic check (2.5.0–2.5.8) cost a wait on long documents and guessed wrong too often, so it was removed by decision.
- **v2.5.8** (Oct 12, 2026) — List keys: a paragraph that still carried the source document's own numbering stayed on that list after the key ("b" showed "35."); the key now clears that numbering first, so the FFT list takes over. The restart check (list starts at 1 after a heading) looks back 40 paragraphs instead of reading the whole document, so v answers at once; a list farther from its heading continues, and you restart it by hand: tag the whole list, then right-click the first item → Restart at 1.
- **v2.5.7** (Oct 9, 2026) — List keys (b h u, v g y): less flicker. The item used to run through bullets and every number level before it settled on the right one; the pressed level is now written last, and a list that already has the right format is not rewritten. Word still redraws between writes, so a short cycle can remain. The result was always correct.
- **v2.5.6** (Oct 9, 2026) — Caption keys (Table / Figure title), all regions: the label FFT inserts used to take the run formatting of the paragraph above it; on a protocol a hidden spacer line (0 pt, 0 % width, black shading) made "Figure 5" a black bar. The caption paragraph is now checked and cleaned after the number is inserted. Fix an existing one by selecting the label and pressing Ctrl+Space.
- **v2.5.5** (Oct 8, 2026) — FFT Script: every OOXML script parses the document before writing it, so a file Word cannot open is never produced.
- **v2.5.4** (Oct 8, 2026) — 2.2 Table type presets: the font size and line spacing are written after the style, so the 略語一覧 preset's 10.5 pt and single spacing now hold.
- **v2.5.3** (Oct 8, 2026) — Step 1.3 header boxes sit where the text lands in every region; under JP the Product box comes first and Company is hidden, as in the partner's header; grey hints corrected.
- **v2.5.2** (Oct 8, 2026) — FFT Script, 略語一覧 option: every other table is pinned off the line grid, so the option is safe on files whose tables were not formatted by 2.2 (their rows used to grow).
- **v2.5.1** (Oct 7, 2026) — Shift+H+H removes any highlight on the selection (yellow too) and adds the cyan flag only where there is none; new Layout switch "Footer: Page N of M".
- **v2.5.0** (Oct 7, 2026) — Bullet and numbering keys remove the marker typed in the text ("(1) ", "1. ", "• ") so it is not shown next to the live one; a numbered list starts at 1 again after a heading and continues otherwise. All regions.
- **v2.4.3** (Oct 7, 2026) — US/EU General: Protocol and ICF document types with the page header preset for them; announcement text keeps its line breaks.
- **v2.4.2** (Oct 7, 2026) — The four header boxes work under JP as well; a second header line is written only when its right box is filled.
- **v2.4.1** (Oct 7, 2026) — USPI: Step 1 keeps the page setup as in the source (margins, the two-column Highlights page); it used to force 1-inch margins and Word collapsed the Highlights into one column.
- **v2.4.0** (Oct 7, 2026) — Step 1.3 is now the page header with four boxes: company and product on the left, two right-hand lines that fill in from the module and can be overwritten, so protocols and ICFs get "Company / Informed Consent Form" over "Protocol no. / Version, Date".
- **v2.3.0** (Oct 7, 2026) — The finalize page is now **FFT Script** at binltools.com/fft/script.html (the old address redirects): pick the country, then the script, then its options; every script card says in plain words what it does and when to run it; the rarely used JP switches (page grid only, keep Normal size, keep East Asian hints) are gone. Day / night look by the time of day, with a ☀ / ☾ switch; the admin page matches.
- **v2.2.1** (Oct 7, 2026) — Keyboard navigation (← →) now steps across a section break, e.g. the first page reserved for the 目次 with Layout → Breaks → Next Page. 3.3 Link Mentions: a 表 / 図 link keeps the formatting of the sentence it sits in; it used to copy the caption's run formatting, which turned one link into a non-Japanese font.
- **v2.2.0** (Oct 7, 2026) — JP page-grid script: new *All other tables to N pt* option and the 略語一覧 table is found on a file that has not been through the pane, so the script can run first; Step 1 reports the line grid. 2.2: **Table type** presets (Standard, 略語一覧, Custom with line spacing and space before/after). 2.5: a subscript faked by shrinking the digits is restored to the surrounding size first; KD added; existing subscripts no longer re-counted.
- **v2.1.17** (Oct 6, 2026) — Finalize page: drop several files in one run, one download each; a file that fails is listed and the others still finish.
- **v2.1.16** (Oct 6, 2026) — Header and footer right-hand text sits on the right margin of every section, landscape pages included (the JP header used to keep the portrait position on a landscape 2.6.3 page; 2.1.15 shipped the template change, 2.1.16 the pane change that let it take effect). Re-run Step 1 on an existing document to pick it up.
- **v2.1.14** (Oct 6, 2026) — Link Mentions reads the whole caption number: "図 2.6.2-13" used to be linked to figure 1 with a stray "3" left behind. Link Sections no longer links "2.5.4" inside "2.5.41".
- **v2.1.13** (Oct 6, 2026) — 3.1 Load Highlights reads the document once instead of asking Word for every paragraph; a long document with one highlight used to take a minute, now seconds.
- **v2.1.12** (Oct 6, 2026) — Caption keys remove a typed label whatever its number (a typed 図 2.6.2-1 under a live 2 used to stay cyan and could not be cleaned by a second key press); the toast reports a changed number.
- **v2.1.11** (Oct 6, 2026) — Link Sections no longer links the module number inside a figure or table mention ("図 2.6.1-1" linked to section 2.6.1 as well as the figure).
- **v2.1.10** (Oct 5, 2026) — Announcements: a red dot on the bell marks an unread announcement; the board re-reads every time it is opened.
- **v2.1.9** (Oct 5, 2026) — Settings: the Documentation button opens the guide list on binltools.com; Sign out and Documentation sit side by side.
- **v2.1.8** (Oct 5, 2026) — finalize page: the result downloads by itself and the page scrolls to the log; the hint under Format whole table matches the 2.1.7 rule; How It Works lists the install, finalize and admin links; the install guide has a screenshot for every step.
- **v2.1.7** (Sep 30, 2026) — Format whole table: alignment follows the source — only pure values and cells the source centres are centred; study numbers and short text stay left (the Sep 25 rule centred them).
- **v2.1.6** (Sep 30, 2026) — finishing script leaves tables untouched unless *Also change tables* is ticked, and ends with a "What changed" summary; the install guide's manifest download link works again.
- **v2.1.5** (Sep 29, 2026) — JP: the heading keys attach their list again (the 2.1.4 font clean-up now runs on caption keys only).
- **v2.1.4** (Sep 28, 2026) — JP: heading and caption keys free the paragraph of a Japanese font inherited from the paragraph above (Track Changes off); finishing script recognises 略語及び略号一覧.
- **v2.1.3** (Sep 28, 2026) — 2.2 keeps bold, italic, underline and colour that cover a whole cell; heading and caption keys remove a typed number that equals the automatic one, cyan when it differs.
- **v2.1.2** (Sep 28, 2026) — heading and caption keys reset the font colour to the style (no more blue captions after a link).
- **v2.1.1** (Sep 25, 2026) — 2.2 font box: type-ahead list with preview; JP hint (Latin font only).
- **v2.1.0** (Sep 25, 2026) — 2.2 rebuilt: **Format whole table** (header rows, first column and long text left, numbers centred, header repeat), merged cells read from the table grid, indents / bullets / bold kept, three-button manual mode, Track Changes on, text guard.
- **v2.0.1** (Sep 23, 2026) — sign-in code screen no longer resets while you read the e-mail.
- **v2.0.0** (Sep 23, 2026) — accounts and licences: sign in once per computer, organizations with seats and expiry, templates served to licensed accounts; finalize page (JP finishing script and label scripts without Python); administrator page.
- **v1.9.4** (Sep 18, 2026) — 2.5 counts only exact-text hits; a converted ～ no longer hides a remaining ~.
- **v1.9.3** (Sep 17, 2026) — 2.5 result under the button is a bulleted list, one line per change type.
- **v1.9.2** (Sep 17, 2026) — 2.5 lists every word it italicised or subscripted (formatting is not tracked).
- **v1.9.1** (Sep 17, 2026) — every button shows the running bar and ends with a result message, including "nothing to do".
- **v1.9.0** (Sep 17, 2026) — JP 1.6 translated labels (typed-number heading styles); 2.5 converts a repeated wave dash once.
- **v1.8.6** (Sep 16, 2026) — General is region-aware: JP regular_1 / regular_1.0 load the JP base; no SOP under JP.
- **v1.8.5** (Sep 11, 2026) — Link Sections for US and EU: same-document sections link, other documents turn blue for docuBridge.
- **v1.8.4** (Sep 11, 2026) — JP 目次 margin to margin; 略語一覧 table 10.5 pt in the finishing script; [M2.6.3.1] black brackets, blue number.
- **v1.8.3** (Sep 10, 2026) — running bar, self-clearing success messages, 3.1 lists every highlight colour; JP 目次 titles at the 略語一覧 level; English ranges → en dash, unit products → middle dot, µ fix.
- **v1.8.2** (Sep 9, 2026) — 2.5 runs in every region (italics + subscripts); JP number–unit spaces; 2.2 keeps italics; Greek letters in TNR via the finishing script.
- **v1.8.1** (Sep 8, 2026) — JP wave dashes unified; reformat_references.py.
- **v1.8.0** (Sep 3, 2026) — 2.5 ranges, Symbol-font repair, reference list blue; [M…] section references; jp_finalize.py; JP header 10 pt, cells centred.
- **v1.7.0 – v1.7.8** (Sep 1, 2026) — 2.5 Scientific Typography (JP); Link Sections (JP); Finalize reordered to 3.1 Highlights / 3.2 Bookmarks / 3.3 Cross-references / 3.4 TOC; fast Highlights; Previous / Next buttons in 3.1; JP finishing reminder; shorter pane texts.
- **v1.6.3 – v1.6.4** (Aug 27, 2026) — pill starts Off on a new computer and pauses while you type in the document; empty figure list skipped.
- **v1.6.2** (Aug 20, 2026) — pill is a button; Track Changes off during Step 1; several citations per parenthesis.
- **v1.6.0 – v1.6.1** (Aug 19, 2026) — Step 1.3 Product and Company; one base template per document family, module number written at Step 1; 2.4 never touches tables; build stamp in the header; Link Mentions and Update All Fields.
- **v1.5.1 – v1.5.3** (Aug 13–18, 2026) — 2.4 Clean Leftover CN Fonts moved from Finalize to Format; JP template fixes.
- **v1.5.0** (Aug 7, 2026) — Step 1.0 Region selector (US / EU / JP); keys U and Y; re-run Step 1 to renumber; self-healing styles; USPI / SmPC skeleton toggle.
