# Writing

- Be concise, without losing meaning or sacrificing tone.
- Always correct spelling and grammar in files you work on, and summarize the corrections. If a correction could change the meaning, ask first.

# Backtick notes

In the text of a page, a backtick (`) is a note to Claude to fix or flesh out the comment or phrase it marks. When working on a file, resolve each one and remove the backtick. If that needs facts you don’t have, don’t invent them: leave the backtick in place and ask. Backticks in scripts, code and Markdown files are ordinary syntax, not notes.

# Typography

Always convert punctuation in the text of files you write or edit to the correct typographical glyph:

- Quotation marks: “ ” and ‘ ’ instead of straight quotes
- Apostrophes: ’ (including before shortened years and words, such as ’90s)
- Em dashes: — instead of `--` or a hyphen used as a dash
- En dashes: – for ranges, such as 8:00–9:00
- Ellipses: … instead of three periods
- Any other punctuation that has a proper glyph, such as × for dimensions and ′ ″ for feet and inches

Replace double spaces in text with a single space, unless they are actually needed. Leave indentation and code alone.

Use literal UTF-8 characters, not HTML entities. Convert only text that readers see, including text in attributes such as `alt` and `title`. Never change the quotes that delimit HTML attributes, or punctuation in tags, URLs, CSS, scripts or code.

# HTML formatting

- Indent each `<li>` two spaces inside its `<ul>` or `<ol>`, and any lines inside a multi-line `<li>` two more.
- Indent each `<dt>` and `<dd>` two spaces inside its `<dl>`.

# Hosting

The documents in `hpde/` must be hosted together in the same folder, with their file names unchanged, so that the links between them work. Link from one to another by file name only, such as `hpde-tech-inspection-form.html#sponsors`, not by a full URL or a path.

# Reporting problems

Whenever you work on a file, always report the problems you find in it, even if they are unrelated to the task. Include the line number of each. Look for problems such as:

- Broken links: check that each URL loads, each relative path exists, and each `#` anchor has a matching `id`. List any you couldn’t check.
- Missing, empty or placeholder links
- Improper HTML, such as unclosed or badly nested tags, duplicate `id`s and invalid attributes
- Missing images or `alt` text
- Outdated or contradictory information

Apart from spelling, grammar and typography, report problems that are outside the task rather than fixing them without being asked. If you find none, say so.
