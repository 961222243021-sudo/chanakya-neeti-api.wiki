# Wiki Publishing

Documentation source is versioned in the main repository under docs/wiki. Native Wiki pages are published separately in this repository's Wiki tab.

## Contents

Normal Markdown files become Wiki pages. Home.md is the home page. _Sidebar.md and _Footer.md provide shared navigation and attribution. Source pages use relative .md links for repository browsing; the exporter converts those links to native Wiki URLs.

## Export the pages

From the project root:

```sh
node scripts/export-wiki.mjs ../chanakya-wiki-export
```

The exporter creates a directory and writes Markdown files only. It does not delete other files, create commits, authenticate or push anything.

## Publish with an authorized Git client

GitHub supports Wiki editing through the web UI or the separate .wiki.git repository. Create the initial page in the UI if uninitialized.

```sh
git clone https://github.com/961222243021-sudo/chanakya-neeti-api.wiki.git ../chanakya-wiki
node scripts/export-wiki.mjs ../chanakya-wiki
cd ../chanakya-wiki
git status
git add -- '*.md'
git commit -m 'Publish complete Chanakya Neeti documentation by Shyam'
git push
```

Review the diff before committing, especially when pages already exist. Use normal authorized GitHub credentials; never put a token into committed scripts or URLs. Changes must reach the Wiki repository's default branch to appear here.

## Publish through the web UI

Open Wiki, create or edit each page, paste exported Markdown, and save. Use the filename without .md as title; spaces are normalized into hyphens in URLs. Preserve Home, _Sidebar and _Footer for their special roles.

## Verify publication

Open Home and follow links. Check sidebar, footer, code blocks and architecture diagram. Confirm every page exists and examples match the API.

Reference: [GitHub Wiki editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

---

[Wiki Home](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Home) · Developed by **Shyam** · © 2026 Shyam. All rights reserved.
