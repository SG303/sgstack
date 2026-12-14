# README notice (baseline v2)

Every repo's README.md carries an AI notice in two places. Copy the parts
below; do not reword them.

## 1. Notice box

At the end of the README header, directly before the first `##` section (the
table of contents). The header order is:

1. Logo, centred, 160 px wide. If it only works on a light or dark
   background, use `<picture>` with both variants.
2. Title, centred.
3. One-sentence tagline, centred and bold.
4. Screenshot with demo data only (leave it out if the project has no
   visual output). Use an English UI and English demo data. If the UI has no
   English, keep it as it is and add a line below the screenshot:
   `<p align="center"><sub>The user interface is in German.</sub></p>`
5. Notice box.

```markdown
<p align="center"><img src="assets/icon.svg" alt="project logo" width="160"></p>
<h1 align="center">project</h1>
<p align="center"><b>What it does in one sentence</b></p>

![project screenshot (demo data)](assets/screenshot.png)
```

Then comes `## Table of Contents` with a link to every `##` section. Pick one
notice variant.

Default (`NOTE`, blue):

```markdown
> [!NOTE]
> Personal project, built with AI coding agents under my supervision. Review the code carefully before you use it.
```

Experimental repos (`WARNING`, amber): early or unstable code, no tests, no
releases, or not used regularly. Keep `WARNING` rare so it stays a signal.

```markdown
> [!WARNING]
> Personal project, built with AI coding agents under my supervision. Review the code carefully before you use it.
> Experimental: not intended for production use.
```

## 2. Status section

At the end of the README, directly before `## License` (or as the last
section if there is none):

```markdown
## Status

Personal project, built with AI coding agents under my supervision. There is
no support and no stability guarantee; review the code carefully before you
rely on it. See [LICENSE](LICENSE) for the warranty terms.
```

Drop the LICENSE sentence in repos without a LICENSE file.
