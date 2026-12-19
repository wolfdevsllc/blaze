# Blaze

**Blazing fast WordPress development. Native to macOS.**

Blaze is a native Mac app for local WordPress development. It runs its own Nginx, MariaDB and PHP, so there is no Docker, no MAMP and no Terminal setup. Create a site in seconds, bring your existing sites over in one step, and work with your live sites from the same window.

[Download for Mac](https://github.com/wolfdevsllc/blaze/releases/latest/download/Blaze.pkg) · [Website](https://blazewp.app) · [Docs](https://docs.blazewp.app) · [Changelog](https://blazewp.app/changelog) · [Report a bug](../../issues/new)

![Blaze Home with the server status, running sites and a list of what needs your attention](.github/assets/blaze-app.png)

## What's new in 0.9.0

- **A new look:** Blaze is organised by what you do. Home shows your server, running sites and what needs your attention, and every site has one page with everything for it.
- **Security (free on your Mac):** check every site for known plugin, theme and core vulnerabilities, changed WordPress files and common malware signs, then fix them with a backup made first.
- **Updates for all sites:** one page lists plugin, theme and core updates across your sites, so you can update a plugin everywhere at once.
- **Inbox:** every email your local sites send lands in Blaze, right in the app.
- **⌘K command palette:** jump to any site, page or setting, and run WP-CLI from the keyboard.
- **Light, Dark and six accent colours.**
- **Sync over SSH (Pro):** pull and push live sites over SSH, with no plugin needed, and undo the last push.
- **Blaze Companion 0.9.0.**

See the [changelog](https://blazewp.app/changelog) for every release.

## Free features

- **Unlimited local sites** with their own Nginx, MariaDB and PHP, managed for you
- **Import Sites** from other apps or backup files, in one step
- **PHP 8.1 to 8.5 per site**, switch any time
- **Automatic SSL** with `.local` domains
- **One-click admin login** to any site's dashboard
- **WP-CLI** with an interactive terminal, using each site's PHP version
- **Templates and site cloning** to start new sites from a setup you like
- **Security checks** for known vulnerabilities, changed core and plugin files, and malware signs
- **Updates page** for plugins, themes and WordPress core across every site
- **Backups** with restore, scheduled daily or weekly, for one site or all of them
- **Inbox** that catches every email your sites send
- **⌘K command palette** to find anything and run WP-CLI from the keyboard
- **phpMyAdmin** for your databases
- **Open in your editor or terminal**: VS Code, Cursor, PhpStorm, Sublime Text and more
- **`blaze` command line tool** to start and stop sites, run WP-CLI and read logs from your terminal
- **Built-in MCP server** so Claude, Cursor and other AI assistants can inspect your local sites, read logs and run WP-CLI
- **Agent skills per site**: standing instructions your AI agents follow for each project

## Blaze Pro

Blaze Pro adds the tools for working with live sites.

- **Blaze Sync:** pull a live site's files and database to your Mac, push selected changes back, or deploy a local site to a new host. Works through the [Blaze Companion](https://docs.blazewp.app/blaze-pro/blaze-sync/) WordPress plugin, or over SSH with no plugin at all.
- **Blaze Tunnel:** share a local site with a public HTTPS link for client reviews or testing on another device
- **Remote Updates:** see which plugins, themes and WordPress versions need updating on your live sites, and update them one by one or all at once
- **Remote site security:** check your live sites for known vulnerabilities without pulling them, and update what's affected
- **Site Audit:** Google Lighthouse scores for your local sites, with a short list of what to fix first
- **Priority support**

One Blaze Pro license covers every platform Blaze runs on. See [pricing](https://blazewp.app/pricing).

## Blaze for Windows

We're building Blaze for Windows as a fully native app, not a port, with the same focus on speed. One Blaze Pro license will cover both Mac and Windows, so you'll never pay twice. [Join the Windows waitlist](https://blazewp.app/windows) to hear first when it's ready.

## System requirements

- macOS 14 (Sonoma) or later
- Apple Silicon Mac

Not on a Mac? See [Blaze for Windows](#blaze-for-windows).

## Install

Download the latest `Blaze.pkg` from the [Releases](../../releases) page or from [blazewp.app](https://blazewp.app), then open it. Blaze downloads its server components on first launch. The [installation guide](https://docs.blazewp.app/getting-started/installation/) walks through each step.

## About this repository

This repository is the issue tracker and release hub for Blaze. The app's source code is not public.

- **Found a bug?** [Open an issue](../../issues/new)
- **Have an idea or a question?** [Start a discussion](../../discussions)
- **Looking for a release?** See [Releases](../../releases)
- **Need help?** Read the [docs](https://docs.blazewp.app) or visit [support](https://blazewp.app/support)

## Reporting issues

When you report a bug, please include:

1. Your macOS version
2. Your Blaze version (Blaze → About Blaze)
3. Steps to reproduce the issue
4. What you expected and what happened instead
5. Screenshots or logs, if you have them ([where to find logs](https://docs.blazewp.app/troubleshooting/logs/))

## License

Blaze is free to download and use. Blaze Pro is a paid plan. All rights reserved. © WolfDevs LLC.

---

<sub>WordPress is a registered trademark of the WordPress Foundation. Apple, Mac, macOS and Apple Silicon are trademarks of Apple Inc. Other product names and logos mentioned here are trademarks of their respective owners and are used only to identify those products. Blaze is an independent product by WolfDevs LLC and is not affiliated with, endorsed by or sponsored by the WordPress Foundation, Automattic or any other company named here.</sub>
