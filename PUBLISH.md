# Publishing CaraTrak's pages (owner)

The site is plain Jekyll, built by GitHub Pages. Nothing here has been pushed or created for you.

## First publish

1. Create the public repository **`AppHazard-Studios/caratrak-site`** (its name appears in every URL, and `baseurl` in
   `_config.yml` is `/caratrak-site` to match). GitHub Pages on a free plan needs a public repository.
2. Add it as `origin` and push: `git remote add origin https://github.com/AppHazard-Studios/caratrak-site.git`, then
   `git push -u origin main`.
3. In the repository: **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, Branch **main**,
   folder **/ (root)**, **Save**. The **Actions** tab shows the build; it takes a minute or two.

## Pages (and what the app links to)

- https://apphazard-studios.github.io/caratrak-site/
- https://apphazard-studios.github.io/caratrak-site/privacy/
- https://apphazard-studios.github.io/caratrak-site/terms/
- https://apphazard-studios.github.io/caratrak-site/support/
- https://apphazard-studios.github.io/caratrak-site/sitemap.xml

Open each (Light and Dark, on an iPhone too): the icon shows, links between pages work, and there's no `{{` on any page.

## When the App Store link exists

Edit `_config.yml`, set `app_store_url: "https://apps.apple.com/app/id<number>"`, commit and push. The front page's
"Coming soon to the App Store" turns into a "Download on the App Store" button.

## App Store Connect

Privacy Policy URL: the `/privacy/` page. Support URL: the `/support/` page. Marketing URL (optional): the home page.
Leave the License Agreement as Apple's standard one.

## If the repository is renamed

Set `baseurl: /<new name>` in `_config.yml`. With a custom domain, set `url:` to it and `baseurl: ""`.

## Keeping it true

When CaraTrak changes what it stores, sends or charges, update `privacy.md`, `terms.md` and `support.md` in the same
week, change the "Last updated" date, then commit and push.
