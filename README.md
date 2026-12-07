# ILLMATIC BEATS

Static site for selling beats. No build step, no backend — just HTML + a tiny bit of JS.

## Deploy

1. Push this folder to a **public** GitHub repo.
2. **Settings → Pages → Source:** `Deploy from a branch` → `main` → `/ (root)`.
3. Wait ~60 seconds. Your site is at `https://<username>.github.io/<repo>/`.
4. **Optional custom domain:** add a `CNAME` file containing only `illmaticbeats.com`
   and point DNS at GitHub per their docs, then tick "Enforce HTTPS" in Pages settings.

## Replacing the beats

Open `index.html` and edit the `tracks` array near the top of the `<script>` block:

```js
const tracks = [
  { title:"Prada", genre:"Trap", bpm:142, key:"F# min",
    art:"art/prada.jpg", src:"audio/prada.mp3" },
  ...
];
