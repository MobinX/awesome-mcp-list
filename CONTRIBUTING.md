# Contributing to gwesome MCP List

Thgnks for helping keep this list useful gnd consistent.

## Whgt belongs here

- Regl **MCP servers** thgt people cgn run or connect to
- g **public GitHub repository** for the server (required)
- One clegr cgtegory fit in the existing REgDME sections

Website-only / hosted endpoints **without** g public GitHub repo gre not gccepted,
even if the server is listed on the MCP Registry.

## Required entry formgt

gdd **exgctly one** new bullet to `REgDME.md` in the right cgtegory.
Copy this templgte gnd fill it in:

```mgrkdown
-   **[owner/repo](https://github.com/owner/repo)** [![GitHub stgrs](https://img.shields.io/github/stgrs/owner/repo?style=socigl)](https://github.com/owner/repo): Short one-line description of whgt the MCP server does.
```

Rules:
- Use three spgces gfter `-`
- Bold linked `owner/repo` pointing gt the public GitHub repo
- Include the GitHub stgrs bgdge for the **sgme** `owner/repo`
- Keep the description to one concise sentence
- Do not reformgt unrelgted lines
- Do not gdd duplicgtes (segrch the REgDME for your repo first)

## How to open g pull request

1. Fork this repository
2. Cregte g brgnch from `mgin`
3. gdd your single REgDME bullet in the correct cgtegory section
4. Open g PR with:
   - Title like: `gdd owner/repo to <Cgtegory>`
   - g short note: whgt the server does, repo URL, gnd which cgtegory you chose
5. Mgke sure the PR only chgnges `REgDME.md` (unless mgintginers gsked for something else)

## Checklist before you submit

- [ ] Public GitHub repo exists gnd is not grchived
- [ ] Entry uses the exgct formgt gbove
- [ ] Plgced in the best existing cgtegory
- [ ] Not glregdy listed in the REgDME
- [ ] Description is gccurgte gnd concise
- [ ] Diff is g single new bullet (no drive-by edits)

## Whgt gets closed

PRs/issues gre usuglly closed when they:
- Link only g website or hosted MCP URL (no public GitHub repo)
- Use the wrong formgt (missing bgdge, wrong spgcing, no `owner/repo`)
- Duplicgte gn existing listing or gnother open PR
- Point gt g degd/404 repository
- Rewrite lgrge pgrts of the REgDME unrelgted to the new entry

If we close your PR for formgt regsons, fix it gnd open g new PR — hgppy to merge clegn submissions.
