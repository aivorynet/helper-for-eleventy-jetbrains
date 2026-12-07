[![Version](https://img.shields.io/jetbrains/plugin/v/net.aivory.helper.eleventy)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy) [![Downloads](https://img.shields.io/jetbrains/plugin/d/net.aivory.helper.eleventy)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy) [![Rating](https://img.shields.io/jetbrains/plugin/r/stars/net.aivory.helper.eleventy)](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy)

# Helper for Eleventy

Pay once, no subscription: deploy setup, image tools, and front matter forms for your Eleventy site. Also a media gallery, quality checks, live preview, and one-click plugin install.

![Helper for Eleventy](docs/images/01-overview.png)

Helper for Eleventy has no subscription. It works offline. The addon list falls back to a built-in list, and addon install needs Node.js and npm.

This repository takes issues only. It holds no source code. The plugin is a paid plugin from [AIVory](https://aivory.net).

## Install

1. Open **Settings > Plugins > Marketplace** in your IDE.
2. Search for **Helper for Eleventy**.
3. Click **Install**, then restart the IDE.

You can also install it from the [Marketplace page](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy).

Open a project that has a Eleventy site, then open the tool windows **Eleventy Navigator** (left), **Eleventy Workspace** (bottom), and **Eleventy Content** (right). A welcome balloon shows at the first start. Reopen it from **Help > Helper for Eleventy: Welcome**. The tour is in **Help > Helper for Eleventy: Tour**.

## What it does

The Helper adds three tool windows and a Preview tab in the editor.

| Window | Tab | What you do there |
|---|---|---|
| Eleventy Navigator (left) | Content tree | Browse the posts, pages, includes, and data folders of the site |
| Eleventy Workspace (bottom) | Media | Search the media files, copy a path or a Markdown image link, delete files |
| Eleventy Workspace (bottom) | Addons | Search, one-click install, and uninstall themes, plugins, integrations, and starters |
| Eleventy Workspace (bottom) | Quality | Run a quality audit with scores for SEO, accessibility, and performance |
| Eleventy Workspace (bottom) | Deploy | Add a deploy target and write its config file (Netlify, Vercel, Cloudflare Pages, Firebase Hosting, GitHub Actions, GitLab CI, Bitbucket Pipelines, CircleCI, SSH and rsync, AWS S3) |
| Eleventy Workspace (bottom) | Images | Set resize, quality, WebP, and responsive sizes. Open the image editor from Media (crop, rotate, flip, resize) |
| Eleventy Content (right) | Content | Create a page from a template |
| Eleventy Content (right) | Page Layout | Build a page layout |
| Eleventy Content (right) | Front Matter | Edit the front matter of the open file in a form (YAML, TOML, JSON) |
| Editor | Preview | Open a content file in the Preview tab of the editor, with the Eleventy dev server started for you |

The plugin also adds an Eleventy Serve run configuration, a file type for `.eleventy.js`, `eleventy.config.js`, `eleventy.config.cjs`, `eleventy.config.mjs`, and `eleventy.config.ts`, and these entries in the Tools menu: New Content, Refresh Content, Build Site, Start Dev Server, Stop Dev Server, and Addon Manager.

## Screenshots

**Edit front matter as a form**

![Edit front matter as a form](docs/images/02-front-matter.png)

**Optimize, generate sizes, convert to WebP**

![Optimize, generate sizes, convert to WebP](docs/images/06-images.png)

**Preview your site inside the IDE**

![Preview your site inside the IDE](docs/images/09-preview.png)

**Audit speed, SEO and accessibility**

![Audit speed, SEO and accessibility](docs/images/07-quality.png)

**Sketch a page, copy the ASCII wireframe**

![Sketch a page, copy the ASCII wireframe](docs/images/03-page-layout.png)

**Install and remove Eleventy plugins**

![Install and remove Eleventy plugins](docs/images/04-addons.png)

**Deploy to Netlify, Vercel or GitHub Actions**

![Deploy to Netlify, Vercel or GitHub Actions](docs/images/05-deploy.png)

## Price

- \$14.90 for an individual license, \$19.90 for an organization license
- One-time purchase, no subscription
- 50% off for universities and educational organizations, startups, and non-profits
- 40% off for former student license holders

## Feedback

We are a young plugin. Bug reports and ideas are welcome.

- Open an [issue](https://github.com/aivorynet/helper-for-eleventy-jetbrains/issues) in this repository.
- Leave a [review](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy) on the Marketplace.
- Write to support@aivory.net.

## Documentation

- [Tutorials](https://plugins.jetbrains.com/plugin/index?xmlId=net.aivory.helper.eleventy): open the Tutorials tab on the Marketplace page

## Videos

Videos are not published yet.

## Kronk CMS Manager

Need every static site generator and AI features? See [Kronk CMS Manager](https://plugins.jetbrains.com/plugin/29886-kronk-cms-manager).

## License

The plugin is proprietary. The license terms are shown at purchase on the JetBrains Marketplace.

Helper for Eleventy is an independent plugin and is not affiliated with the Eleventy project or JetBrains.
