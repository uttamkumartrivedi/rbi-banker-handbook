# Contributing

Thanks for improving **RBI Banker's Handbook**.

## What we want

- **Accuracy first.** Every factual change must cite an official RBI, DICGC, BRBNMPL, ReBIT, IFTAS, or RBIH source.
- **Diagrams that teach.** A Mermaid diagram should show a relationship, flow, or structure — not decorate a list.
- **Exam usefulness.** Prefer a clear comparison table or a one-line definition over a long essay.
- **No duplication.** If a fact belongs in one chapter, link to it instead of repeating it in three places.

## Data snapshot

The repository is dated **11 December 2026**. If you update a rate, officeholder, or policy decision:

1. Change the value everywhere it appears (README, chapter, revision sheet).
2. Update the **data snapshot** date in the README.
3. Add or update the source link.
4. Check that the Mermaid diagrams still show the correct rate.

## Mermaid rules

- Use `flowchart TD` or `flowchart LR` for structure and flows.
- Use `timeline` only for chronological milestones.
- Use `sequenceDiagram` only for interactions over time.
- Quote labels containing spaces, `%`, `₹`, parentheses, or punctuation.
- Avoid node IDs that collide with Mermaid keywords (`end`, `graph`, `class`, `state`).
- Keep one idea per diagram.
- Test the diagram on GitHub's Mermaid renderer or [mermaid.live](https://mermaid.live/) before opening a PR.

## Pull request checklist

- [ ] Facts cite an official source.
- [ ] Rates and dates match the README snapshot.
- [ ] Mermaid blocks render without errors.
- [ ] No broken relative links.
- [ ] Spelling and grammar checked.
- [ ] The change is focused; unrelated edits are separate PRs.

## Style

- Use **₹** for Indian rupees in prose; use **Rs** inside Mermaid labels if the renderer struggles.
- Prefer **per cent** in Mermaid labels and **%** in tables.
- Use **RBI** on second reference; spell out **Reserve Bank of India** on first use in a chapter.
- Use **Section 42, RBI Act** and **Section 24, BR Act** consistently.
- Avoid predictions; state the current policy and the source date.

## License

By contributing, you agree that your contribution is licensed under **CC BY 4.0**, the same as the repository.
