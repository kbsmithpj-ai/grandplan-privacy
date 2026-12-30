# grandplan-privacy

Sends visitors from the old address, privacy.grandplanapp.com, to the current policy at
https://grandplanapp.com/privacy/.

- `index.html` handles the old address itself.
- `404.html` is the same page. GitHub Pages serves it for every other path, so old deep links get there too.
  Keep the two files identical.
- `CNAME` keeps the custom domain attached. Don't delete it.

The policy that was published here (effective July 6, 2026) is in this repository's history:
`git show 20594de:index.html`
