# Tables and Lists

> This page demonstrates **advanced tables** and **list styles** supported by GitHub-flavored Markdown.

---

## Task lists (checkboxes)
- [x] Project setup
  - [x] Create repo
  - [x] Enable wiki
- [ ] Write pages
  - [x] Home
  - [ ] Tables and Lists
    - [ ] Add advanced tables
    - [x] Add nested checklist example
- [ ] Review & publish

> Tip: Use `- [ ]` or `- [x]` for interactive checkboxes in GitHub.

---

## Unordered lists
- Dash bullets
* Asterisk bullets
+ Plus-sign bullets
  - Nested level 1
    - Nested level 2
      - Nested level 3

You can mix bullet types and indent by two (or four) spaces to nest.

---

## Ordered lists
1. First
2. Second
3. Third
   1. Sub-one
   2. Sub-two
4. Fourth

You can also start numbering at any value, e.g.:

5. Start at five
6. Six

---

## Mixed lists (ordered inside unordered and vice versa)
- Step A
  1. Sub-step 1
  2. Sub-step 2
- Step B
  - Sub bullet a
  - Sub bullet b

---

## Simple GFM table (basic columns + alignment)
| Feature        | Supported? | Example / Notes              |
|:---------------|:----------:|:----------------------------|
| Tables         | ✅         | GitHub Flavored Markdown     |
| Checklists     | ✅         | Use `- [ ]` / `- [x]`        |
| Inline code    | ✅         | `npm i`                      |
| Long text wrap | ✅         | Cells will wrap automatically |

### Alignment examples
| Left aligned | Center aligned | Right aligned |
|:-------------|:--------------:|--------------:|
| left text    | center text    |        right  |
| a            | b              |            c  |

---

## Code in table cells

Inline code is safe:

| Tool  | Command example |
|-------|-----------------|
| Node  | `npm i express` |
| Git   | `git status`    |
| JSON  | `{"ok": true}`  |

For multi-line/fenced code you should place the code block *below* the table (recommended) or use HTML `<pre><code>` in a cell if you need it inline.

Fenced code block (place below table):
```bash
# Example - keep fenced blocks outside table for best results
npm init -y
npm i express
```

Example of using `<pre><code>` in a table cell (works in GitHub wikis that allow HTML):
| Name | Example JSON |
|------|--------------|
| Config | <pre><code>{ "ok": true, "items": [1,2,3] }</code></pre> |

---

## Escaping pipes and special characters
| Example | Note |
|--------:|------|
| Use `\|` | Escape pipe characters with backslash if you need to include `|` in a cell |
| Backticks inside cell | Use single backticks for inline code `like this` |

Example: `A \| B` renders the pipe character inside the cell.

---

## HTML table (merged cells, rowspan/colspan)
Use raw HTML when you need colspan/rowspan or more complex layouts:

<table>
  <tr>
    <th colspan="2">Merged Header</th>
  </tr>
  <tr>
    <td rowspan="2">Row span</td>
    <td>Cell A</td>
  </tr>
  <tr>
    <td>Cell B</td>
  </tr>
</table>

> Note: Mixing HTML and Markdown is supported in GitHub pages/wikis, but styling may differ. Use HTML when Markdown tables are insufficient.

---

## Definition list (via HTML)
<dl>
  <dt>Term</dt>
  <dd>Definition of the term.</dd>
  <dt>Another Term</dt>
  <dd>Another definition with more details.</dd>
</dl>

---

## Task checkboxes inside table cells
You can use checkboxes in table cells, but rendering/interaction may vary—placing tasks outside tables is often clearer.

| Task                    | Done?      |
|-------------------------|:----------:|
| Write docs              | - [x] Done |
| Add examples            | - [ ] Todo |
| Final review            | - [ ] Todo |

---

## Complex / long tables (wrap and readability)
| ID | Name        | Description (long text will wrap; keep sentences short for readability) |
|:--:|:-----------:|:-------------------------------------------------------------------------|
| 1  | alpha       | This is a long description — GitHub will wrap the text in the cell automatically. |
| 2  | beta        | Another long description that demonstrates wrapping, lists, and inline `code` usage. |

---

## Tips & Best Practices
- Keep fenced code blocks *outside* of table cells for predictable rendering.
- Use HTML tables when you need merged cells (`colspan` / `rowspan`).
- Prefer simple, readable tables: long text is fine, but break up content across columns if possible.
- Use nested lists for hierarchical tasks and outline-style docs.
- Use inline code for one-liners in cells. For multi-line snippets, link to a gist or put the snippet below the table.

---

## Examples to copy-paste

**Small task-list**
```markdown
- [x] Done
- [ ] Pending
  - [ ] Subtask
```

**Small table**
```markdown
| Feature | Status |
|---------|:------:|
| Tables  | ✅     |
| Images  | ✅     |
```

---

That's everything for `Tables-and-Lists.md` — full, ready-to-copy Markdown covering both lists and tables (basic → advanced).  
```
