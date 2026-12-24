<p align="center">
  <a href="https://die-zukunft.ch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
      <img alt="die-zukunft.ch: Manifest, Vision und Programm" src=".github/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

Die Website von [Die Zukunft](https://die-zukunft.ch) auf Deutsch, Französisch, Italienisch und Englisch, gebaut mit [Zola](https://www.getzola.org) und dem Theme [avenir](https://github.com/zukunft-ch/avenir). Die technische Anleitung ist auf Englisch.

<p align="center">
  <a href="https://die-zukunft.ch"><img src=".github/assets/website.png" alt="Startseite von die-zukunft.ch mit dem Drahtgitter-Kreuz" width="760"></a>
</p>

## Prerequisites

- [Zola](https://www.getzola.org) **0.22.1 exactly** (pinned in `mise.toml` and in the Cloudflare Pages `ZOLA_VERSION` env var)
- `mise` task runner (recommended — it installs and selects the pinned Zola)

> **Do not build with Zola 0.23+.** 0.23 moved to Tera v2 and removed shortcodes and
> template macros, which the avenir theme relies on (`{% import %}` macros, the `faq` /
> `callout` / `newsletter_form` shortcodes). A plain `zola` from Homebrew is 0.23.x and fails
> with `Unknown tag` on `{% import %}`. Use `mise run build` / `mise exec -- zola …`, or
> activate mise in your shell so `zola` resolves to 0.22.1. Upgrading is a separate theme
> migration (macros → components, shortcodes → components).

## Development

You can start a development server with live reloading:

```sh
mise dev
```

or directly (with the pinned version):

```sh
mise exec -- zola serve
```

## Building for Production

```sh
mise build
```

or directly (with the pinned version):

```sh
mise exec -- zola build
```

The generated site will be in the `public/` directory.

## Verification and Cleaning

```sh
mise check    # Check for errors without building
mise clean    # Remove the `public/` directory
```

## Tasks Configuration (`mise.toml`)

The `mise.toml` file defines the following tasks:

```toml
[tasks.dev]
description = "Start Zola development server"
run = "zola serve"

[tasks.build]
description = "Build the site for production"
run = "zola build"

[tasks.check]
description = "Check the site for errors without building"
run = "zola check"

[tasks.clean]
description = "Remove the public/ output directory"
run = "rm -rf public/"
```

## Configuration

See `config.toml` for site settings, SEO (`generate_sitemap`, `robots.txt`), and multilingual support (DE/FR/IT).

## Form submissions

The form worker (`worker-forms/`, `api.die-zukunft.ch`) stores contact messages, newsletter
sign-ups and membership applications in Workers KV and emails a notification to the
verified inbox in the worker secret `NOTIFY_TO` (membership notifications carry no personal data). To read them:

```bash
mise run forms                 # overview: open applications, latest contacts, counts
mise run forms members --all   # all applications
mise run forms admit <key>     # record the board's decision (also: reject, left, delete)
mise run forms help
```

The admin token is the secret `cloudflare-forms-admin`, fetched through the `secret` tool (Proton Pass)
when `$ADMIN_TOKEN` is not set. Without a token, the
Cloudflare dashboard shows the same data under Storage & Databases → KV → `FORMS`.
Notification failures are logged: `cd worker-forms && npx wrangler tail form-handler`.
