# Janet Meng personal site

One static HTML file, no build step, no dependencies.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire site. Styles are inline in a `<style>` block. |
| `Janet_Meng_Resume.pdf` | Linked from the sidebar and the contact section. |
| `.nojekyll` | Stops GitHub Pages from running Jekyll over the folder. |
| `CNAME` | Created automatically by GitHub when you set a custom domain. Don't delete it. |

## Fix before deploying

Search `index.html` for each of these:

- **`janetmeng`**: your GitHub username (2 occurrences: the sidebar and the contact row)
- **`janetmeng.github.io`**: your domain, in `og:url` and `canonical` (2 occurrences)

## Structure

```
About                                 one sentence
Work & Research Experience            thesis, Google x3, independent study, Notre Dame, Stanford, UCSC
Projects                              course projects, hackathons, iOS apps
Volunteering & Community Engagement   volunteering, Duke, Castilleja
Awards
Contact
```

## Editing

Design tokens (colors, fonts, spacing) are the `:root` variables at the top of the
`<style>` block. A dark palette is defined below them under
`@media (prefers-color-scheme:dark)` and follows the visitor's system setting.

To add an entry, copy an existing `<div class="entry">` block and edit it. The pieces are:

- `<p class="kicker">`: the small colored label (Projects only). Variants: `kicker`, `kicker proj`, `kicker hack`
- `<h3>`: title
- `<h4>`: subtitle, role, or dates
- `<p class="stack">`: the tech tag row
- `<p class="links">`: link buttons. To add Code / Paper / Slides links to a project, add
  `<p class="links"><a href="https://...">Code</a></p>` after its tag row.

Preview locally:

```
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploying (GitHub Pages)

1. Create a repo named `janetmeng.github.io`
2. Upload these files to the root of the `main` branch
3. Settings → Pages → Source: "Deploy from a branch" → `main` / `/ (root)` → Save
4. Live in about a minute at `https://janetmeng.github.io`

### Custom domain

1. Settings → Pages → Custom domain → enter the domain → Save
2. At your registrar, add these DNS records:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | janetmeng.github.io |

3. Once DNS resolves, tick "Enforce HTTPS"
