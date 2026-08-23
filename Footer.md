# Footer Template

This page defines the standardized footer used across all wiki pages. Every page in this wiki ends with a consistent navigation block so readers can always find their way to related content.

---

## Template

Copy the block below and paste it at the very end of each wiki page. Replace `CurrentPage` with the name of the page you are editing (to make it bold) and adjust the "Related pages" list to include the 3-5 most relevant neighbors.

```markdown
---

> **Next steps:** [Home](Home) · [Architecture](Architecture) · [Scoring](Scoring) · [API-Reference](API-Reference) · [Configuration](Configuration)
>
> [Development-Guide](Development-Guide) · [Extending](Extending) · [FAQ](FAQ) · [Roadmap](Roadmap) · [Policies](Policies) · [Contributing](Contributing)
```

### Rules

1. **Always start with `---`** (horizontal rule) to separate the footer from page content.
2. **Use blockquote (`>`) formatting** so the footer visually stands out.
3. **Bold the current page** in the first row if it appears there.
4. **Keep it to two rows** max -- the first row has the 5 most common destinations, the second row has the rest.
5. **All links use wiki-style relative links** (`[Label](PageName)`) -- never full GitHub URLs for wiki pages.
6. **No trailing blank lines** after the footer block.

---

## Per-Page Customization

Each page should emphasize its closest neighbors in the first row. The table below shows the recommended primary links for each page.

| Page | Primary links (row 1) | Secondary links (row 2) |
|------|----------------------|------------------------|
| **Home** | Architecture, Scoring, API-Reference, Configuration, Development-Guide | Extending, FAQ, Roadmap, Policies, Contributing |
| **Architecture** | Home, Scoring, API-Reference, Development-Guide, Extending | Configuration, FAQ, Roadmap, Policies, Contributing |
| **Scoring** | Home, Architecture, API-Reference, Configuration, Development-Guide | Extending, FAQ, Roadmap, Policies, Contributing |
| **API-Reference** | Home, Architecture, Scoring, Configuration, Development-Guide | Extending, FAQ, Roadmap, Policies, Contributing |
| **Configuration** | Home, Architecture, Development-Guide, API-Reference, Scoring | Extending, FAQ, Roadmap, Policies, Contributing |
| **Development-Guide** | Home, Configuration, Extending, Architecture, Contributing | Scoring, API-Reference, FAQ, Roadmap, Policies |
| **Extending** | Home, Development-Guide, Architecture, Contributing, Scoring | Configuration, API-Reference, FAQ, Roadmap, Policies |
| **FAQ** | Home, Scoring, API-Reference, Configuration, Roadmap | Architecture, Development-Guide, Extending, Policies, Contributing |
| **Roadmap** | Home, FAQ, Policies, Scoring, Contributing | Architecture, Configuration, Development-Guide, Extending, API-Reference |
| **Policies** | Home, FAQ, Contributing, Roadmap, Scoring | Architecture, Configuration, Development-Guide, Extending, API-Reference |
| **Contributing** | Home, Development-Guide, Extending, Policies, Architecture | Scoring, API-Reference, Configuration, FAQ, Roadmap |

---

## Implementation Notes

- This template was introduced in the v2.3.0 wiki rewrite.
- Existing pages that already had footer-like sections (Development-Guide, FAQ, Roadmap, Policies, Extending) were updated to use this standardized format.
- The `Footer` page itself does not carry the standard footer (to avoid a self-referential link).

---

*This page is a wiki internal reference. It is not linked from the main navigation table on [Home](Home).*
