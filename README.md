# 🎆 New Year countdown with a surprise message

> **New Year Countdown with Surprise Message & Fireworks – Free HTML Template**. A New Year countdown page that unlocks a personal message with fireworks at midnight. Free, customizable HTML template to surprise your girlfriend, boyfriend or friends on New Year's Eve.

A starry night page that counts down to midnight on New Year. At midnight the button unlocks and opens your message with gold and rose fireworks.

**Live demo:** https://ziadelhabashy.github.io/new-year-countdown-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the block described below, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block:

```js
const CONFIG = {
  RECIPIENT: 'Her Name',
  SENDER: 'Your Name',
  YEAR: '2027',              // the new year it counts down to
  UTC_OFFSET: '+02:00',      // time zone of midnight (+02:00 = Egypt)
  MESSAGE: [ '[First line of your message]', '[Second line]' ],
  CLOSING: '[Closing, e.g. Yours, always]',
  NTFY_TOPIC: ''             // optional, see below
};
```

**Test it before midnight:** add `?preview` to the end of the link, e.g. `https://USERNAME.github.io/new-year-countdown-template/?preview`. Don't send that link to them, send the normal one.

**Optional phone notification:** install the free [ntfy](https://ntfy.sh) app, subscribe to a made-up topic name (like `my-secret-topic-8271`), and put that name in `NTFY_TOPIC`. You'll get a notification when they open the message.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers, and respects "reduce motion" settings.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free love & gift templates

- [Digital Flower Bouquet with Love Card](https://github.com/ziadelhabashy/flower-bouquet-template) · [live demo](https://ziadelhabashy.github.io/flower-bouquet-template/)
- [Digital Love Letter with Envelope & Photos](https://github.com/ziadelhabashy/love-letter-template) · [live demo](https://ziadelhabashy.github.io/love-letter-template/)
- [I Love You Flower Game](https://github.com/ziadelhabashy/flower-game-template) · [live demo](https://ziadelhabashy.github.io/flower-game-template/)
- [Growing Heart Love Page](https://github.com/ziadelhabashy/growing-heart-template) · [live demo](https://ziadelhabashy.github.io/growing-heart-template/)
- [Digital Invitation Card with Wax Seal & RSVP](https://github.com/ziadelhabashy/invitation-card-template) · [live demo](https://ziadelhabashy.github.io/invitation-card-template/)
- [I Love You to the Moon and Back](https://github.com/ziadelhabashy/love-distance-template) · [live demo](https://ziadelhabashy.github.io/love-distance-template/)

## Keywords

new year countdown, new year surprise, happy new year website, fireworks html, countdown timer template, new year message for girlfriend, new year's eve gift, romantic website
