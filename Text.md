# Text

## Adding text

Pick the **Text** tool (`T`), click the page and type. Double-click existing text (or right-click ▸ **Edit text**) to edit it in the Text panel. With no text selected, **Text ▸ Text** sets the defaults new text starts with; with text selected it changes that text.

## Text settings (Text ▸ Text)

| Setting | |
|---|---|
| **Font** | Every font installed on your computer, with a search box, plus the fonts you make in CutCraft. |
| **Size** and **Style** | Size and the font's styles (bold, italic…). |
| **Vertical** | Letters stacked top to bottom. |
| **Weld** | Fuses overlapping letters into one outline, so the blade doesn't cut each letter where script letters touch. |
| **Align** | Left, centre or right for text with several lines. |
| **Char spacing**, **Line spacing** | Space between letters and between lines. |
| **Kerning** | Click between two letters to adjust just that pair; **Reset all** clears your adjustments. |
| **Curve** | Bends the text round a circle - positive arches it up (badges), negative curves it down, 0 is straight. |
| **Glyphs** | Every character in the font, including decorative swashes and symbols; click one to add it. |
| **Ungroup to letters** | Each letter becomes its own text you can move, rotate or resize. |
| **Ungroup to lines** | Each line becomes its own text. |
| **Convert text to path** | Turns the text into ordinary shapes (it's no longer editable as text). |

**Single-line fonts** draw each letter as a pen stroke instead of an outline. CutCraft marks them; give them a **Sketch** (pen) action when cutting.

## Text on a path

Select the text and a path, then **Attach text to selected path** - the text runs along the path. **Start offset** moves it along; **Detach from path** returns it to a straight line.

## Spelling

**Tools ▸ Spelling** (with text selected) checks the text against a Hunspell dictionary. It finds LibreOffice's dictionaries automatically, or **Browse for .aff file…** to pick one. Misspelt words show **suggestions**; **+ dictionary** adds a word to your own list.

## Adding fonts from the web (Text ▸ Web fonts)

Fonts added here go into CutCraft's own fonts folder - they're there every time you start CutCraft, without installing them in Windows.

- **Open-licensed fonts:** **Show fonts** lists over 2,000 fonts from [Fontsource](https://fontsource.org), nearly all under the SIL Open Font License, so they're free to use for things you sell. Search by name or pick a category (sans serif, serif, display, handwriting, monospace), then **Add**. CutCraft downloads the regular style, plus bold and italic where the font has them. Fonts you already have show **✔ added**.
- **Browse FONT Repo:** **🌐 Browse FONT Repo** opens the site in a browser inside CutCraft; click a font's download arrow and it's added straight away. (On Linux it needs the WebKitGTK packages when building - see [Art, Templates and Generators](Art-Templates-and-Generators).)
- **Any font file:** **➕ Add font file…** adds a `.ttf` or `.otf` you've downloaded - from FONT Repo, Google Fonts, dafont or anywhere else. Many free fonts are for personal use only, so check the licence before selling what you make.

Added fonts appear in the Text panel's font list straight away.

## Making your own font (Text ▸ Fonts)

1. **New font** and give it a name.
2. Draw or trace a letter, select it, and assign it to a **Key** (set **Drawn at em size**, **Side bearing** and **Baseline at the bottom of each letter** as needed).
3. Repeat for each letter. **Left-to-right as** sets the order when you assign several at once, and **Space width** the size of a space.
4. Your font appears in the Text font list. **Type with this font** switches the selected text to it, and **Export .ttf…** saves it as a normal font file for other programs. **Delete font** removes it.

## Mail merge (Text ▸ Mail merge)

Make many personalised copies - name tags, labels, numbered tickets.

1. Put placeholders such as `{{Name}}` in your text.
2. Select the template (text and anything with it), **Load CSV…** whose header row names the fields (`.csv`, `.tsv` or `.txt`).
3. Set the **Spacing** between copies, the **Page margin**, and **Merge**. CutCraft fills the pages with one copy per row, adding pages as needed.

Built-in fields work with or without a CSV:

| Field | |
|---|---|
| `{{serial}}` | Serial number: **First serial** plus **Serial step** for each copy |
| `{{serial:0000}}` | Serial number padded with zeros to 4 digits |
| `{{row}}` | The copy number, starting at 1 |
| `{{date}}`, `{{time}}` | Today's date, the current time |

**Numbered copies (no CSV needed)** makes a number of copies with just the built-in fields filled in.
