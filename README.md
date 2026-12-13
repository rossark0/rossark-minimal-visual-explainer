<img width="100%" alt="A quiet one-page explainer in Geist: a title with one dark takeaway line, a three-step flow, two bars, tabs, numbered steps and a thin table" src="docs/preview.png" />

# Minimal Visual Explainer

For founders and researchers who want a breakdown people will actually read.

Give your agent the research, the playbook or the comparison, and it builds one self-contained HTML page that explains it visually without looking like a dashboard. Flows, bars, tabs, numbered steps and thin tables, in Geist with three colors. Hierarchy comes from weight and color, not size, and every number has a source.

The page above is the template the skill starts from.

## Install

```bash
npx skills add rossark0/rossark-minimal-visual-explainer
```

The build script needs Python 3, npm (it embeds the Geist font from the `geist` package) and, for the screenshots, `pip install playwright && playwright install chromium`.

## Why use it?

Ask an agent to explain something visually and you get a dashboard: big numbers in colored cards, icons on everything, gradients, five font sizes. It looks busy and says little.

This skill keeps the page quiet so the content carries it:

- **One conclusion up top.** A title, a gray subtitle and one dark sentence with the takeaway. Details go in tabs.
- **Facts apart from guesses.** Every claim is tagged `fact` (seen in the source) or `inference` (the agent's read), and every number links to its source in the footer.
- **A small set of parts.** Flow steps, bars, tabs, example cards, numbered steps and a thin table. No shadows, gradients, icons or emoji.
- **It checks its work.** The build saves desktop and mobile screenshots, and the agent looks at both before handing the page over.

## Try it

- "Use rossark-minimal-visual-explainer to break down how these 3 apps grow on TikTok."
- "Turn these notes into a step-by-step playbook page."
- "Compare these four pricing pages on one page, with the numbers side by side."

## Reference

- **[SKILL.md](./SKILL.md)**: The skill. When to use it, the design and writing rules, every component and the build steps.
- **[template.html](./assets/template.html)**: The starting page, with every component in place.
- **[build.py](./scripts/build.py)**: Embeds the Geist fonts and saves desktop and mobile screenshots.

## Design

- Background `#FDFDFC`, ink `#21201C`, body `#63635E`
- Geist 400 and 500, one size for titles and body
- One 760px column

## Credits

Geist font by Vercel (SIL Open Font License). Made by Ross ([@rossark0](https://x.com/rossark0) on X).
