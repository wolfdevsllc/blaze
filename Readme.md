# Blaze

**Blazing fast WordPress development. Native to macOS.**

Blaze is a native Mac app for local WordPress development. It runs its own Nginx, MariaDB and PHP, so there is no Docker, no MAMP and no Terminal setup. Create a site in seconds, bring your existing sites over in one step, and work with your live sites from the same window.

[Download for Mac](https://github.com/wolfdevsllc/blaze/releases/latest/download/Blaze.pkg) · [Website](https://blazewp.app) · [Docs](https://docs.blazewp.app) · [Changelog](https://blazewp.app/changelog) · [Report a bug](../../issues/new)

![Blaze app window with a list of local and live sites, and the Create New Site and Import Sites buttons](.github/assets/blaze-app.png)

## What's new in 0.8.0

- **Import Sites (free):** move your sites in from Local, MAMP PRO, MAMP, XAMPP, Herd or Valet, or from a backup file (All-in-One WP Migration, UpdraftPlus, Duplicator, WP Engine and other hosts), database included. File → Import Sites.
- **Deploy to a live site (Pro):** take a site you built on your Mac live on any host. Blaze pushes the files and database to a fresh WordPress install and changes the URLs for you.
- **Sign in with Blaze:** activate Blaze Pro by signing in on blazewp.app. No license key to copy.
- **Faster pulls:** pulling a live site is much faster, and you can stop a pull partway.
- **Blaze Companion 0.8.0:** the WordPress plugin has a new look, one-click activation with your Blaze account, and one button that copies the connection details for the app.

See the [changelog](https://blazewp.app/changelog) for every release.

## Free features

- **Unlimited local sites** with their own Nginx, MariaDB and PHP, managed for you
- **Import Sites** from other apps or backup files, in one step
- **PHP 8.1 to 8.5 per site**, switch any time
- **Automatic SSL** with `.local` domains
- **One-click admin login** to any site's dashboard
- **WP-CLI** with an interactive terminal, using each site's PHP version
- **Templates and site cloning** to start new sites from a setup you like
- **Backups** with restore, scheduled daily or weekly
- **Email testing** that catches every outgoing email
- **phpMyAdmin** for your databases
- **Open in your editor or terminal**: VS Code, Cursor, PhpStorm, Sublime Text and more
- **`blaze` command line tool** to start and stop sites, run WP-CLI and read logs from your terminal
- **Built-in MCP server** so Claude, Cursor and other AI assistants can inspect your local sites, read logs and run WP-CLI
- **Agent skills per site**: standing instructions your AI agents follow for each project

## Blaze Pro

Blaze Pro adds the tools for working with live sites.

- **Blaze Sync:** pull a live site's files and database to your Mac, push selected changes back, or deploy a local site to a new host. Works through the [Blaze Companion](https://docs.blazewp.app/blaze-pro/blaze-sync/) WordPress plugin.
- **Blaze Tunnel:** share a local site with a public HTTPS link for client reviews or testing on another device
- **Remote Updates:** see which plugins, themes and WordPress versions need updating on your live sites, and update them one by one or all at once
- **Site Audit:** Google Lighthouse scores for your local sites, with a short list of what to fix first
- **Priority support**

One Blaze Pro license covers every platform Blaze runs on. See [pricing](https://blazewp.app/pricing).

## System requirements

- macOS 14 (Sonoma) or later
- Apple Silicon Mac

Not on a Mac? Blaze for Windows is on the way. [Get notified](https://blazewp.app/windows).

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
