<div align="center">

<img src="assets/banner.png" width="100%" alt="Verso — see who's on the other side">

**See who's on the other side.**

Scan the accounts you follow on Instagram, find the ones that do not follow
you back, and unfollow only the ones you pick — from a single script that
runs inside your own browser.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<p>
<img src="https://img.shields.io/badge/TypeScript-5-201F1D?style=for-the-badge&logo=typescript&logoColor=EDE9E2&labelColor=201F1D" alt="TypeScript 5"><img src="https://img.shields.io/badge/Preact-10-201F1D?style=for-the-badge&logo=preact&logoColor=EDE9E2&labelColor=201F1D" alt="Preact 10"><img src="https://img.shields.io/badge/Sass-201F1D?style=for-the-badge&logo=sass&logoColor=EDE9E2&labelColor=201F1D" alt="Sass"><img src="https://img.shields.io/badge/Webpack-5-201F1D?style=for-the-badge&logo=webpack&logoColor=EDE9E2&labelColor=201F1D" alt="Webpack 5">
</p>

**[Live →](https://trippixn.com/verso)**

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

Verso is a private project. This is a preview of what it does and how it's
put together — the source stays private.

**One pasted script** · zero installs · nothing leaves the browser

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

|  |  |
|:-:|:-:|
| <img src="assets/tile-launch.png" width="450"> | <img src="assets/tile-results.png" width="450"> |
| **Launch** — one button, no account setup; the scan uses the session you are already logged into | **Results** — alphabetised, filterable by verified, private, and no-picture, with a running summary |

|  |  |
|:-:|:-:|
| <img src="assets/tile-settings.png" width="450"> | <img src="assets/tile-landing.png" width="450"> |
| **Settings** — the four delays that pace the scan and the unfollow queue, and whitelist import/export | **Landing** — copy the script or drag the bookmarklet, then run it on instagram.com |

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

## <img src="assets/icon-zap.png" width="22" align="top"> &nbsp;How it works

```
  instagram.com ─────────────────────────────────────────────────┐
  (your logged-in session)                                       │
                                                                 │
     paste ▶  ┌───────────────────────────┐                      │
              │           Verso           │                      │
              │                           │   follow list, paged │
              │  Scan loop ───────────────┼──► private GraphQL   │
              │   jittered delays,        │◄──                   │
              │   pause / resume          │                      │
              │                           │                      │
              │  Whitelist ── localStorage│                      │
              │   click an avatar to keep │                      │
              │                           │   one POST per user  │
              │  Unfollow queue ──────────┼──► friendships API   │
              │   paced, logged, filtered │                      │
              └───────────────────────────┘                      │
                                                                 │
  nothing else. no server, no key, no account of ours ───────────┘
```

The script mounts over the Instagram page and drives two loops. The **scan**
pages through the follow list with jittered delays and a longer pause every
six requests; it can be paused and resumed mid-run. The **unfollow queue**
sends one request per selected account, waits between each, and rests for five
minutes after every five. Both sets of delays are user-tunable and persisted.

**Whitelist.** Click an avatar to keep that account out of every future
selection. It lives in `localStorage`, exports to JSON, and imports back with
merge or replace, so a list built on one machine survives to the next.

**Preview mode.** On `localhost` the bundle swaps Instagram for a dozen
fixture accounts, which is how every screenshot above was rendered and how the
interface is worked on without touching a real account.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

## <img src="assets/icon-layers.png" width="22" align="top"> &nbsp;What it's made of

| | |
|:--|:--|
| **UI** | Preact through the React compat alias, TypeScript, Sass |
| **Build** | Webpack to one file; the masthead font and the mark ride inside it as data URIs |
| **Delivery** | The built script is spliced into a landing page with a copy button and a bookmarklet |
| **Type** | Judas Caps for display, the same face as the trippixn.com masthead |

> [!WARNING]
> Verso talks to Instagram's private endpoints and automates unfollowing, which
> Instagram's terms do not allow. Its delays exist to stay under the rate
> limits. Use at your own risk.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** &nbsp;·&nbsp; [discord.gg/syria](https://discord.gg/syria)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<sub>Verso is a private project. This repository is a preview — the source is not published.</sub>

</div>
