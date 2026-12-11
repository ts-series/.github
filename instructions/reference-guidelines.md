# Guidelines for Writing References

## Formatting

### Do

- Number headings (`## 1`, `### 1.1`). Assume two levels by default and use a third level (`#### 1.1.1`) only if the content already has it. Deeper headings are unnumbered.
- Write headings in Title Case (`of`, `and`, `to`, `by`, `in`, `with` stay lowercase).
- Put three blank lines before `##`, two before `###` and deeper, one between consecutive headings and one between heading and text.
- Name subsections for classes after the class.
- Keep TOC and anchors identical to the headings. Check all links after renumbering.
- Write member lists as name in backticks, two trailing spaces and the description on the next line.
- Indent code with 4 spaces, write semicolons, Stroustrup braces with `else` and `catch` on their own lines, and lowercase SQL keywords.

### Don't

- No single-child sections.
- No repeated parent names in subheadings.
- No direct succession of subheadings, except `##` followed by `###` if no introduction is needed.
- No comments, guard-style `if` chains, ARIA attributes or personal data in code.


## Writing Style

### Do

- Write direct sentences in present tense, imperative for instructions.
- Say everything once and link instead of repeating.
- Explain terms before using them and use them exactly.
- Connect every sentence to the previous one within a paragraph.

### Don't

- No em dashes; use connected subordinate clauses instead.
- No sentence starts with the product name over and over.
- No redundant closing sentences.


## Content Requirements

### Do

- Check every statement against the current source code and use the current API names.
- Check the finished text for contradictions, unverified statements and features that no longer exist, and report every finding to the author.
- List unverifiable parts separately.
- Order the content from basic to advanced topics, so that every section relies only on earlier ones.
- State pitfalls and surprising behavior where they occur, such as destructive defaults, bypassed mechanisms and limits of type inference.
- Give minimal, runnable examples with the result type where it is not obvious.

### Don't

- No statements from memory.
- No described features that no longer exist.
- No unverified parts presented as certain.
- No statements that contradict other parts of the document, including examples that contradict the text.
