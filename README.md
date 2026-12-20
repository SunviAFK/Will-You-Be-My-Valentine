# Will You Be My Valentine? 💖

A single-file, interactive Valentine's page: a greeting, a typewriter love letter, a catch-the-hearts game, the big question (with a playful, shrinking "No" button), and a date-planning form. No build step — just open `index.html` in a browser or host it anywhere static (GitHub Pages, Vercel, Netlify, ...).

Live demo: https://sunvizamin.bro.bd/valentine/

## Customize with a link (no code needed)

Click the **✏️ Customize** button on the page, enter their name, your name, and optionally your email, then copy your personal shareable link. It looks like:

```
https://sunvizamin.bro.bd/valentine/?c=x7k2p9Qm4...
```

The name/from/email are **encoded into the `?c=` code**, so nothing readable (no name or email) appears in the link. Static hosting can't create a real random folder per person, so the random-looking code in the URL carries the customization instead; the page decodes it in the browser and personalizes the greeting, letter, signature, and date-reply email. (This is encoding/obfuscation, not encryption — don't put secrets in it.)

Plain URL parameters also work if you prefer to build a link by hand:

```
https://sunvizamin.bro.bd/valentine/?name=TheirName&from=YourName&email=you@example.com
```

| Parameter | What it does |
| --- | --- |
| `name` | Their name — used in the greeting ("Hey TheirName! 💖") and the letter ("Dearest TheirName, ...") |
| `from` | Your name — added as the letter's signature |
| `email` | Your email — the date-planning form reply is sent here via [formsubmit.co](https://formsubmit.co) (first submission asks you to confirm your email) |

All parameters are optional; without them the page shows generic placeholder text. Names with spaces should be URL-encoded, e.g. `?name=Mary%20Jane`.

## Customize by editing code (fork it)

Fork this repo and edit the `CONFIG` block near the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  recipientName: "Beautiful",  // default greeting name
  senderName: "",             // your name (signature)
  email: "",                  // where the date reply is sent
  letter: "Dearest {name},\n\nYour letter here..."  // {name} is replaced automatically
};
```

Link parameters override these defaults, so a fork can set its own defaults and still share personalized links.

Other easy tweaks in `index.html`: the theme colors (`:root` CSS variables), the GIFs, the food options in the date form, and the cycling "No" button messages (`noMessages` array).

## Notes

- Everything is in one file: HTML, CSS, and JavaScript. Fonts, GIFs, and confetti load from CDNs.
- If no email is provided, the date form simply shows the success message without sending anything.
