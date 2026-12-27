# Subero website

The site for [Subero](https://apps.apple.com/us/app/subscription-tracker-subero/id6468889771), at https://subero.markrsh.com.

Plain HTML and CSS. There's no build step and no JavaScript.

## Before it goes live

Search the `.html` files for `[` to find every placeholder:

- `[SUPPORT EMAIL]`, on every page. Also add the address to the empty `mailto:` link in `support.html`.
- `[REPLY TIME]` in `support.html`.
- `[DATE]` and the bracketed text in `privacy.html`, `terms.html` and `support.html`. Then delete each page's "Placeholder text" notice.

## Preview

Run `npx serve` in this folder. Links leave out `.html`, as GitHub Pages allows, so opening the files directly won't follow them.

## Hosting on GitHub Pages

1. In **Settings > Pages**, deploy from the `main` branch, `/ (root)` folder.
2. At the DNS provider for `markrsh.com`, add a `CNAME` record: `subero` pointing to `markrsh-apps.github.io`.
3. Back in **Settings > Pages**, check that the custom domain is `subero.markrsh.com`, and turn on **Enforce HTTPS** when it's offered.

`404.html` uses links from the domain root, so it needs the custom domain to look right.
