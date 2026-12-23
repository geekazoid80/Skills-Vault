---
name: macos-office-docs
description: "Use when rendering .pptx or .docx to PDF on a Mac with PowerPoint or Word via osascript, or editing an EXISTING .docx, .pptx or xlsx cell in place keeping formatting: no PDF appears, AppleEvent timed out (-1712), save as 'missing value' (-1708), python-pptx drops media, read-only Box Drive file, Word conflict copy, text split across runs, building on a house template. Also Windows: Word saves encrypted, PDF shows only a Microsoft Information Protection notice, COM edits land in a table cell. Not for new decks without a template, Linux rendering or Google Docs."
metadata:
  version: 1.4.0
---

# macOS Office Docs

> **Skill marker**: When applying this skill, begin your reply with `[skill: macos-office-docs]` on its own line so the transcript shows the skill fired. If multiple skills fire on the same reply, emit each marker on its own line at the top: transparency over neatness.

## Overview

Two halves of working with an Office file on a Mac. **Part A** renders a `.pptx` or `.docx` to a PDF so you can look at it. **Part B** changes an existing document in place without regenerating it and without losing its house format. Read Part B before editing, Part A before rendering.

**Core principle:** look at the document in the renderer the audience will use (Office itself), and change a document at the level that preserves every part of it. Both halves fail silently: a clean run, exit 0, and no PDF, or a saved deck that has quietly lost parts.

**Version stamp.** The splice recipe in Part B was added 2026-10-29 from a 32-page proposal built on Word for Mac with `python3` (no `python-docx`, no `lxml`), `pandoc` and Poppler. The base notes were learnt 2026-08-06 on macOS (Darwin 25.5.0) with Microsoft PowerPoint for Mac, `pdftoppm` from Homebrew Poppler, python-docx 1.2.0 and python-pptx 1.0.2. LibreOffice was not installed. The "new document on a template package" recipe and the "Word will not open anything" note were added 2026-11-02, from an 11,000-word response document and a workbook built on Word for Mac 16.114 and macOS Darwin 25.6.0, where Word and Pages could not be driven by script at all.

## When this does NOT fire

- Building a new deck or document from nothing, with no house template whose styles, header and footer you must keep: use a generation skill. (With a template to reuse, see "Building a NEW document on a house template's package" in Part B.)
- Unattended, headless or Linux work: LibreOffice is the right tool there, because the Office route below needs a logged-in GUI session and can raise a one-time automation prompt.
- Google Docs or Slides.

## Part A: render a .pptx to PDF with Office AppleScript

```bash
osascript <<'APPLESCRIPT'
with timeout of 540 seconds
  tell application "Microsoft PowerPoint"
    repeat while (count of presentations) > 0
      close presentation 1 saving no
    end repeat
    open POSIX file "/abs/path/deck.pptx"
    save presentation 1 in POSIX file "/Users/<me>/Downloads/deck.pdf" as save as PDF
  end tell
end timeout
APPLESCRIPT
pdftoppm -jpeg -r 110 ~/Downloads/deck.pdf slide     # slide-1.jpg ... zero-padded from 10 pages up
```

**Word works the same way.** Verified headless twice: a 14-page policy `.docx` on 2026-08-09 and a one-page throwaway on 2026-10-02, both to PDF in `~/Downloads`. Only the dictionary terms differ:

```bash
osascript <<'APPLESCRIPT'
with timeout of 540 seconds
  tell application "Microsoft Word"
    open POSIX file "/abs/path/doc.docx"
    set d to active document
    save as d file name "/Users/<me>/Downloads/doc.pdf" file format format PDF
    close d saving no
  end tell
end timeout
APPLESCRIPT
```

Word may already be running, so address only the document you opened and close only that one. Do not name an AppleScript variable `before` or `after`; both are reserved words and fail with a `-2741` syntax error. **Word did not reproduce trap 1.** Re-tested on 2026-10-02 with a throwaway document, saving to a plain `/private/tmp/<name>.pdf`. The call ran into the AppleEvent timeout (`-1712`) at 90 seconds and `osascript` reported an error, but Word was still working: it wrote a valid one-page PDF to that path about two minutes after the call began, so there was no sandbox refusal there. While it was busy, Word also refused `close` on the document (`-1708`, "doesn't understand the close message"), including on a retry a few seconds later, and accepted it only once the save had finished. So in Word the timeout is trap 2 at work, not a failed export. Why that save took two minutes is not known (a first write to a new folder is the obvious suspect, and no dialog was seen). A save into an agent scratchpad under `/private/tmp/claude-501/...` returned promptly with a valid PDF. Give Word the long `with timeout`, and after any `-1712` wait and look for the file and the open document before retrying or trying another folder. PowerPoint's silent no-file behaviour was not re-tested in that run.

### When Word will not open anything at all (an environment fault, not your file)

Seen 2026-11-02. `open POSIX file` exits clean, `count of documents` stays 0, `active document` is `missing value`, and the next call fails with `missing value doesn't understand the "save as" message (-1708)`. Before debugging the package, run the SAME script on a document you know is good (the house template itself). **If that also opens nothing, the fault is the session, not your file**, and no change to your XML will fix it. Pages showed the same way: `AppleEvent timed out (-1712)` on a plain open-and-export. A full-screen capture (`screencapture -x`) came back entirely black, which is the tell that no usable GUI session was available (display asleep or the session locked), and why the Office AppleScript route needs a live desktop. Do not loop retries, do not move the file between folders hoping one is allowed, and do not chain sleeps. Tell the operator the render was NOT done, run the non-render checks below, and hand over a file that the first person to open it in Word will update (contents field) and export. A document the operator opened and re-saved in Word themselves is a legitimate render check: ask for it.

Non-render checks that do not need Office: parse every XML part (`xml.etree`), `textutil -convert txt` and `pandoc -t plain` both read it, grep the text for names and words that must not appear, and look at the header and footer images by converting them to JPEG with `sips` (an image can carry an address or a project name that no text search will find).

### The two traps (observed with PowerPoint; the Word note above says how Word differs)

1. **The Office sandbox refuses writes outside the user's standard folders and returns NO error and NO file.** Saving into `/private/tmp/...` (including an agent scratchpad under it) gives a clean `osascript` run, exit 0, empty output, and no PDF anywhere. It is not a permission error you can catch. **Write to `~/Downloads` (or `~/Documents`, `~/Desktop`) and move the file afterwards.** Reading an input from `/private/tmp` is fine; only the write is blocked. Isolate it by changing only the output path. For a live operator, reuse the SAME output path across iterations, since each new location can prompt for access.
2. **The default AppleEvent timeout is 120 seconds and an image-heavy deck exceeds it.** The result is `execution error: Microsoft PowerPoint got an error: AppleEvent timed out. (-1712)`. That is a client-side timeout, NOT a failure: the app had opened the file and kept working. Confirm with `tell application "Microsoft PowerPoint" to return name of every presentation` before retrying, and wrap everything in `with timeout of 540 seconds`.

### Other interface facts

- `close presentation 1 saving no` inside `repeat while (count of presentations) > 0` works. `repeat with p in (every presentation) ... close p` throws `-50 Parameter error`.
- An open document can be addressed by name: `set p to presentation "deck.pptx"`.
- **Dead end:** `sdef "/Applications/Microsoft PowerPoint.app"` emits nothing useful, so the dictionary cannot be grepped for verbs. Use the classic Office terms (`save ... in ... as save as PDF`) directly.
- **Dead end:** System Events UI scripting fails `-1728 osascript is not allowed assistive access`. The Office app's own dictionary needs no assistive access, so never route through System Events for this.
- Office bundles its own fonts under `/Applications/Microsoft PowerPoint.app/Contents/Resources/DFonts` (Calibri, Aptos and others) even when Font Book and `system_profiler SPFontsDataType` do not list them. A deck in Calibri renders true in Office while a font check against the system list says it is missing. Check DFonts before concluding a font will substitute.

### Why Office rather than LibreOffice for visual QA

Office is the renderer the audience will actually use, so text fit, font metrics and layout are exact. LibreOffice substitutes fonts it lacks, which makes overflow checks unreliable (the first-party `pptx` skill says the same).

## Part B: change an existing .docx or .pptx and keep its format

**Read text:** `textutil -convert txt -stdout file.docx`. For a pptx, read with `python-pptx` (read-only) or unzip `ppt/slides/slide*.xml`.

**Rename or literal substitution:** unzip, `sed -i '' 's/OLD/NEW/g'` the relevant `*.xml` parts, and rezip preserving **every** part:

```bash
(cd ex && zip -q -X -r OUT '[Content_Types].xml' _rels docProps word $(ls -d customXml 2>/dev/null))
```

For a pptx use `ppt` in place of `word`. Check with `unzip -t`.

**docx content edits** (add a section, insert a table row, rewrite a paragraph): `python-docx` is safe and format-preserving. Clone an existing paragraph or row element (`copy.deepcopy(p._p)` or `deepcopy(row._tr)`, then `addprevious` / `addnext`) so styles and list numbering carry over. Set text by putting all of it in `run[0]` and clearing `runs[1:]`. `Document.save()` is fine for docx.

### python-pptx `save()` is LOSSY for a deck you must keep faithful

`Presentation.save()` repackages the deck and **drops parts** (75 entries became 56 in one deck, including the empty `ppt/media/` directory) even though the slide edits applied correctly. Use `python-pptx` to IDENTIFY the exact text, then make the change at the XML level (unzip, edit `ppt/slides/slide*.xml`, rezip preserving all parts). Verify the `unzip -l` entry count against the original before the file goes anywhere.

- Slide text usually sits contiguous in one `<a:t>`, and `&` is stored as `&amp;`, so a full-string replacement works if you XML-escape `& < >` in both the search and replace strings.
- Misses come from (a) a paragraph split across runs and (b) a curly apostrophe (U+2019) in the XML against a straight `'` in your key. Fall back to replacing a short apostrophe-free fragment, or just the offending character.

### Synced cloud folders (Box Drive) and Word

- **Box marks synced files read-only** (`-r--------`) after upload. `chmod u+w` before overwriting, or `cp` fails "Permission denied". That is not necessarily an open-file lock; check `lsof` and the `~$` lock files to tell them apart.
- **A file open in Word during your write** produces a Box conflict copy `name (user).docx`, and the open Word session can save the OLD content back over your write. Symptoms: your change is missing on re-read and a twin file appears. Tell them apart by content (grep for the change), keep the correct one, and open the FRESH synced copy afterwards, never a stale Word window. Ask the operator to close Word before you write.
- **Deleting a synced file** (a stale conflict copy): `mv` it to `~/.Trash/` so it is recoverable (Box keeps its own trash too), never `rm`. Re-confirm the delete with the operator at the time.

### Editing a docx beside its author (direct OOXML, no Word needed)

Use this when `python-docx` is not installed, the document carries Track Changes or hundreds of tracked insertions, or a person is saving it while you work. Learnt 2026-10-15 on a 9 MB, 200-page proposal edited in several rounds while its author kept working in Word, using Word for Mac, `python3` with `lxml` (`python-docx` not installed) and `pandoc`; re-check the points on a different toolchain.

- **Snapshot, edit the snapshot, byte-compare, then write.** Copy the live file, edit the copy, and immediately before writing confirm the live file is still byte-identical to the copy you started from (`cmp`) and that no `~$` lock file exists. If it changed, re-read and redo; otherwise the author's next save silently wins. Make a backup first and say that it predates their later edits.
- **Word renames embedded media on every save** (`image12.png` becomes `image69.png`). Never find an image by file name: follow the drawing's `wp:docPr` and `a:blip r:embed` to the relationship, then to the part.
- **Text is split across runs, and deleted text lives in `w:delText`.** Replace across the `w:t` elements of one paragraph (put the replacement in the first affected run and trim the rest), skip anything inside `w:del`, and keep run properties. A replacement confined to one run silently misses.
- **New paragraphs:** deep-copy a neighbouring paragraph's `w:pPr`, drop its `w:numPr` and any `w:rPr/w:ins` or `w:del` markers, then add runs. **Do not restructure a table that carries `w:tblGridChange` or tracked rows;** edit cell text only.
- **Insert an image** with a new media part, a relationship id in `word/_rels/document.xml.rels`, a `wp:inline` drawing with a unique `wp:docPr id`, and a width no larger than the text width.
- **Direct edits are untracked even when Track Changes is on.** Say so in the hand-off.
- **Prove the change:** `unzip -t` the output, parse every edited part, then convert old and new with `pandoc -t plain` and diff them. Only the intended lines may differ.
- **Spreadsheets:** `sharedStrings` are shared between cells, so write an inline string (`t="inlineStr"`) on the one cell and leave the shared string alone. Edit the sheet XML rather than saving through `openpyxl`, which drops cached formula values and can drop images. A Box file marked read-only (`-r--------`) is a cue to write a new copy beside it, not to `chmod` it.

### Splicing generated sections into a template docx (stdlib only)

Use this when a house template (cover, header and footer, contents, style set) must stay exactly as it is and new sections are written elsewhere, for example in markdown. Learnt 2026-10-29 on a 9 MB, 32-page proposal template, with `python-docx` and `lxml` not installed. Do not feed the template to `pandoc` and ship the result: the output loses the cover and the house formatting of every section you did not write.

- **Split the body into top-level blocks and index them.** Walk `word/document.xml` with a small depth counter over `w:p`, `w:tbl`, `w:sdt` and `w:sectPr`, then print each block's index, style and first words. Splice by index, and assert the block count and the heading text at each index before changing anything, so a changed template fails loudly instead of landing content under the wrong heading.
- **Replace the body under a heading, or insert after it.** Delete the empty or placeholder blocks, then insert the generated blocks after the heading block. Keep any picture paragraph you want in place (swap the media file's bytes, not the relationship). A template may style a body paragraph as a heading by mistake, which puts the whole paragraph into the contents; replace that block rather than keeping it.
- **Generate the XML by hand in the template's own run properties** (font, size, colour read from a neighbouring paragraph), with paragraph spacing and justification copied from it. For bullets reuse the template's own bullet `w:numId` (read it from an existing bullet paragraph) and `ListParagraph`. **Never import the numbering, styles or style ids that `pandoc` generated into the template**: the ids collide and silently re-number or restyle the existing sections.
- **Tables:** copy the template's table style id, border colour and header shading; set fixed widths that sum to the text width; mark the header row `w:tblHeader` and every row `w:cantSplit`. Highlighted placeholders are a `w:highlight` run property, easy to find and strip before submission.
- **Refresh the contents on open** with `<w:updateFields w:val="true"/>` in `word/settings.xml`. Order matters in that file: insert it before `w:hdrShapeDefaults` (after `w:characterSpacingControl`), not at the top. Drop any stale cached contents entry that still carries replaced text.
- **If you must use `pandoc --reference-doc` to make a standalone file,** the output still carries every image, comment part and relationship of the reference document (a 9.5 MB file from a 0.5 MB body). Strip image relationships that `document.xml` no longer references, delete the orphaned media, and remove the `comments*.xml` parts with their relationship and content-type overrides. Keep media that the header and footer relationships still use.
- **Verify like a reader.** `unzip -t`, parse every edited part, grep the text for names that must not appear, then export to PDF with Word (Part A) and look at the pages that changed. `qlmanage -t -s 1400 -o <dir> file.docx` writes a thumbnail of page one only; it is a cheap sanity check that the file opens, not a render. If the first Word export hits `-1712`, call `activate`, retry with a longer `with timeout`, and check for the file before concluding anything: the second attempt on the same file produced the PDF into an agent scratchpad under `/private/tmp`.

### Building a NEW document on a house template's package (stdlib, no python-docx)

Use this when the content is new (every section, not a splice into existing ones) but the house look must carry: styles, numbering, header and footer. Learnt 2026-11-02 building a long response from a template, with `python3` only; the `pandoc --reference-doc` route in the splice section above carries the same baggage and is the wrong tool here too.

- **Start from the template's zip and keep only what the new document needs:** `word/styles.xml`, `numbering.xml`, `theme/theme1.xml`, `fontTable.xml`, `settings.xml`, `webSettings.xml`, `footnotes.xml`, `endnotes.xml`, the header and footer parts with their `_rels` and only the media those two use. Write a fresh `word/document.xml` whose root start tag is copied from the template's (it carries every namespace declaration) and whose last element is the template's own final `w:sectPr` (page size, margins, header and footer references).
- **Drop what must not travel:** comment parts and `people.xml` (they carry reviewers' names), `customXml`, `docProps/custom.xml`, any sensitivity-label part (`docMetadata`), plus their `Override` entries in `[Content_Types].xml` and their relationships. Rewrite `docProps/core.xml` and `app.xml` from scratch: the template's `lastModifiedBy` names a real person and its `app.xml` carries the old page and word counts. Write a new `word/_rels/document.xml.rels` listing only what is left.
- **Read the template's own look from a neighbouring paragraph and reproduce it by hand:** run fonts, size and colour, paragraph spacing and justification, the bullet `numId` (read it from an existing bullet paragraph), the table style id, border colour and header shading. Do not import numbering or style ids from another generator, since ids collide.
- **Replace the cover.** A template's cover is nearly always artwork for its original subject (a flag, a place, a named project). Reusing the page would carry the wrong subject onto the new document. Write a text cover instead and let the header and footer carry the house identity.
- **Settings:** add `<w:updateFields w:val="true"/>` before `w:hdrShapeDefaults` so the contents builds when opened; a TOC field with a placeholder result is enough. This raises a one-time prompt in Word, which is another reason to expect the first opener to update fields.
- **Internal notes:** put drafting notes in the text as highlighted runs (`w:highlight` yellow) so they are easy to find and strip, and report the count. Never leave one in a file that goes out.
- **Verify without Office** (see "When Word will not open anything at all"), then say plainly that the render was not checked.

### House style: scanning for em dashes

If the house style bans em dashes, scan for U+2014 with a literal glyph match or a Python codepoint check (`chr(0x2014) in line`), never a PCRE byte-escape such as `\xe2\x80\x94`. Some `grep` builds (ugrep) silently fail to match a byte-escape and the scan false-passes. Replace a `Label`, dash, `value` pairing with a colon and prose em dashes with a comma or semicolon. On terse slides a plain-hyphen range such as `3-5 yrs` is fine.

## Sensitivity labels, and Word COM on Windows

Learnt 2026-12-22 with Microsoft Word for Microsoft 365 driven from PowerShell 7 on Windows 11; not checked on a Mac.

- **A default sensitivity label can apply to any file Word saves.** The saved `.docx` is then encrypted (first bytes `D0 CF 11 E0`, not `PK`), so zip and XML tools cannot read it, and a PDF export is rights-protected (renderers show one notice page). A file built from a labelled reference document inherits that label. Do not strip the label to get round this. Say which label the file carries and let its owner choose.
- **Layout check without a readable export:** make an unlabelled copy of the package with every letter and digit in `w:t` masked (so no content is in it), open it in Word with the window visible in Print Layout, and write each page from `ActiveWindow.Panes(1).Pages(i).EnhMetaFileBits` through `System.Drawing` to PNG. Word may still label the copy on save, so open it read-only and capture without saving.
- **`InsertParagraphAfter` on the paragraph just before a table:** `.Next()` can return the table's first cell, so the new text lands inside the table. Append to the existing paragraph, or check `Range.Information(12)` (inside a table) before writing.
- **Adding a column:** `Table.Columns.Add(<column to insert before>)` works on a uniform table; set every column width afterwards.
- **Compare the page count before and after a COM edit.** A jump of several pages is how a narrow or swollen cell shows up when you cannot see the page.
- A Word COM script can outlast a two-minute tool limit. Give it a long timeout, and do not start a second copy while one runs.

## Red flags

- A render command that exited 0 with no PDF, and a conclusion that Office "cannot export" (check the output path first).
- Retrying after `-1712` without asking the app what it is doing; it is probably still working.
- Saving a deck you must keep faithful with `python-pptx` `save()`.
- Rezipping with a hand-picked file list that omits a part, or skipping the `unzip -l` count against the original.
- Overwriting a Box-synced file without checking whether Word has it open.
- `rm` on a synced file instead of `mv` to the Trash.
- Writing to a document without a fresh byte-compare against the snapshot you edited.
- Finding a replaced image by its file name after Word has saved the document.
- Saving a workbook through a library when only a few cells needed to change.
- Running a template through `pandoc` and shipping the result, or importing its numbering and style ids into the template.
- Treating a Quick Look thumbnail as a render of the whole document.
- Rewriting the XML of a document that Word will not open, when Word also opens nothing for a known-good file. The session is at fault, not the package; say the render was not done.
- Shipping a new document that reused a template cover, comment parts, last-modified names or a sensitivity-label part from the template.
- Retrying a timed-out Word save, or trying another output folder, before checking whether the first save is still running; a busy Word refuses `close` (`-1708`) and the file can appear minutes later.

## Bottom line

Render with Office itself, write the PDF into `~/Downloads` and move it, and wrap the call in a long timeout; treat `-1712` as a slow job, not a failure. Edit at the XML level (or with `python-docx` for content) and never save a deck you must preserve through `python-pptx`; confirm the part count against the original. Close Word before writing into a synced folder. The Word recipe is the same shape, with its own dictionary terms and a slower, noisier timeout on a new output folder (the save finishes late, and `close` is refused meanwhile).

## Scope notes (moved from the description)

Use when turning a .pptx or .docx into a PDF to look at on a Mac (visual QA of a deck or document using Microsoft PowerPoint or Word driven by AppleScript or osascript, no LibreOffice), or when changing an EXISTING .docx or .pptx in place while keeping its formatting (rename, literal text substitution, add a table row or section, harmonise wording). Symptoms and trigger phrases include osascript exits 0 but no PDF appears, 'AppleEvent timed out (-1712)', the Office sandbox refusing /private/tmp, python-pptx save drops parts or media, 'edit the deck without regenerating it', a Box Drive file that is read-only, Word reverting my edit or spawning a conflict copy, textutil to read a docx, editing a docx the author may be saving at the same time, Word renaming embedded images on save, replacing text that is split across runs, changing one cell of an xlsx without a library save, splicing generated sections into a template docx, pandoc reference-doc output carrying the template's images and comments, a Quick Look thumbnail showing only page one, a new docx built on a house template's styles and header and footer without python-docx, Word 'open' returning no document or 'save as' failing with 'missing value' (-1708) even on a known-good file. Also on Windows: a Word file that saves as encrypted or a PDF export that shows only a Microsoft Information Protection notice (default sensitivity label), and Word COM edits that land text inside a table cell. NOT for generating a new deck or document from nothing (no house template to reuse), NOT for headless or Linux rendering, NOT for Google Docs or Slides.
