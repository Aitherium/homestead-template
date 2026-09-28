# homestead-template

A free home on the web: a plain static site, published by GitHub Pages, at
`<name>.aitherium.org`.

## How it works

- Your site lives at **`https://<name>.aitherium.org`**. The Homestead app in
  AitherOS picks the name, turns on GitHub Pages for this repository, and points
  the address at it.
- `CNAME` holds that address. The Homestead app writes it for you; leave it as it
  is unless you are moving the site.
- There is no build step. What is in this repository is what gets served.

## Edit it

1. Change `index.html` (and add any pages, images or styles you like).
2. Commit and push to the default branch.
3. GitHub Pages publishes the change, usually within a couple of minutes.

You can edit in the GitHub web editor (press `.` on the repository page) or clone
it and use any editor.

## Your Sprite

`sprite-embed.js` shows your Sprite on the page. Put the slot wherever you want it:

```html
<div data-aither-sprite data-homestead=""></div>
<script src="./sprite-embed.js" defer></script>
```

On `<name>.aitherium.org` the script reads the name from the address, so
`data-homestead` can stay empty. It reads one public pet card, sends no cookies
and no credentials, and shows a quiet "offline" card when it cannot reach it.

## Files

| file | what it is |
|---|---|
| `index.html` | the front page |
| `404.html` | shown for any address that does not exist |
| `sprite-embed.js` | the Sprite card, no dependencies |
| `CNAME` | your address, written by the Homestead app |
| `.nojekyll` | serve files as they are, with no Jekyll processing |

## Removing it

If you delete this repository or turn off Pages, AitherOS removes the address too,
so nobody else can claim it.
