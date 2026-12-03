<div align="center">

<img src="assets/logo.png" width="120" alt="Verso">

# Verso

**A Tampermonkey userscript that shows who doesn't follow you back on Instagram, and unfollows only the ones you pick.**

<img src="assets/scan.gif" width="100%" alt="Verso opening on Instagram, scanning 412 following and 372 followers, and landing on the 47 accounts that don't follow back">

One click inside Instagram reads who you follow and who follows you back,
right in your own browser. No password, no app, no account to sign up for:
just the list, sorted, with the people who left you since last time.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<p>
<img src="https://img.shields.io/badge/TypeScript-5-201F1D?style=for-the-badge&logo=typescript&logoColor=EDE9E2&labelColor=201F1D" alt="TypeScript 5"><img src="https://img.shields.io/badge/Preact-10-201F1D?style=for-the-badge&logo=preact&logoColor=EDE9E2&labelColor=201F1D" alt="Preact 10"><img src="https://img.shields.io/badge/Sass-201F1D?style=for-the-badge&logo=sass&logoColor=EDE9E2&labelColor=201F1D" alt="Sass"><img src="https://img.shields.io/badge/Webpack-5-201F1D?style=for-the-badge&logo=webpack&logoColor=EDE9E2&labelColor=201F1D" alt="Webpack 5"><img src="https://img.shields.io/badge/Tampermonkey-userscript-201F1D?style=for-the-badge&logo=tampermonkey&logoColor=EDE9E2&labelColor=201F1D" alt="Tampermonkey userscript"><img src="https://img.shields.io/badge/FastAPI-201F1D?style=for-the-badge&logo=fastapi&logoColor=EDE9E2&labelColor=201F1D" alt="FastAPI">
</p>

**[Live →](https://trippixn.com/verso)** &nbsp;·&nbsp; **[Install →](https://trippixn.com/verso/verso.user.js)**

<sub>Verso is a <b>Tampermonkey userscript</b>: a small script your browser runs on instagram.com, not an app or an extension of its own.<br>
Get <a href="https://www.tampermonkey.net">Tampermonkey</a> (Chrome, Firefox, Edge, Safari), click Install, then open Instagram and tap the gold V. It updates itself.</sub>

</div>

<div align="center">

Verso is a private project by [Trippixn](https://trippixn.com). This is a
preview of what it does and how it feels. The source stays private.

**~7,000 lines TypeScript** · **~1,400 lines Sass** · **170+ tests** · 36 custom 3D gold icons

</div>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-play-dark.png"><img src="assets/icon-play-light.png" width="22" align="top" alt=""></picture> &nbsp;See it in action

**Pick, keep, unfollow.** Tick the accounts you're done with, star the ones
you want to keep no matter what, and start the run. Verso works through the
list at a human pace, rests between batches, and shows every result live.
Changed your mind? Re-follow is one click.

<img src="assets/unfollow.gif" width="100%" alt="Ticking four accounts, keeping one with the star, then the unfollow run finishing with Re-follow on every row">

**Who left, who's new.** Every scan is compared with the last one, so you see
who unfollowed you, who followed you, and who you followed since. Mutuals,
fans and everyone you follow are one tab away, with search that highlights as
you type.

<img src="assets/changes.gif" width="100%" alt="The Changes tab listing who unfollowed you and who is new, then Mutuals searched for 'lina'">

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-spark-dark.png"><img src="assets/icon-spark-light.png" width="22" align="top" alt=""></picture> &nbsp;Highlights

- **Runs where you already are.** A small gold V sits on Instagram. One click
  opens Verso over the page, using the session you're already logged in with.
- **Your lists stay with you.** Follow lists are read and kept in your own
  browser, and never sent anywhere.
- **Safe by design.** Human pacing with rests, a daily limit, and an instant
  stop if Instagram pushes back. A half-finished run can be picked up later.
- **Kept list.** Star the accounts you never want to unfollow and they stay
  out of every run.
- **Fast to work with.** Filters (private, verified, no posts, no bio), sorts,
  keyboard shortcuts, and export to CSV or JSON.
- **Always current.** Installs once through Tampermonkey and updates itself.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-code-dark.png"><img src="assets/icon-code-light.png" width="22" align="top" alt=""></picture> &nbsp;A peek at the code

The whole interface is one small Preact app, styled from a single set of
tokens:

```scss
.verso {
  --v-ground:  #0d0e10;   /* the night behind it all */
  --v-surface: #141518;   /* cards and bars          */
  --v-ink:     #f2f3f5;   /* words                   */
  --v-soft:    #a3a6ad;
  --v-accent:  #d4af37;   /* the gold of the V       */
}
```

"Who left you" is a comparison of two scans, kept small enough to store
thousands of accounts in the browser:

```ts
const leftFollowers = missingFrom(previous.followers, nowFollowers);
const leftFollowing = missingFrom(previous.following, nowFollowing)
  .filter(p => !unfollowedByVerso.has(p.id));

// Gone from both lists at once: the account was deactivated, not a goodbye.
const deactivated = leftFollowers.filter(p => leftFollowingIds.has(p.id));
```

**Built with:** TypeScript and Preact · Sass · Webpack, bundled into one
Tampermonkey userscript · a small Python FastAPI service for usage and error
logs · Node's test runner and pytest.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** &nbsp;·&nbsp; [discord.gg/syria](https://discord.gg/syria)

<sub>Verso is a private project. This repository is a preview — the source, its build and its services are not published. The accounts in the demos are made up.</sub>

</div>
