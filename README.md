# FlowBubble (release builds)

Built files of the FlowBubble chat widget: one zero-dependency vanilla JS file (about 18 KB gzipped) that adds a chatbox to any page and talks to a FLOWAPP webhook. The widget renders inside a Shadow DOM, so the host page's CSS can't break it.

## Files

| File | Use |
|---|---|
| `flowbubble.v0.6.0.js` | Versioned build. Cache it long-term (`Cache-Control: public, max-age=31536000, immutable`). |
| `flowbubble.min.js` | The latest build, same content. Use a short cache time if you serve it. |
| `flowbubble.v0.5.0.js` | The previous version (`data-guest-form="required"` shows the form before chatting instead of a sheet on the first message). |
| `flowbubble.v0.4.2.js` | An older version (no Home screen, cover or avatar image). |
| `flowbubble.v0.4.1.js` | An older version (does not tell staff when the visitor closes the page). |
| `flowbubble.v0.4.0.js` | An older version (no name and version under the chat). |
| `flowbubble.v0.3.1.js` | An older version (no staff relay). |
| `flowbubble.v0.3.0.js` | An older version (tooltip without the typing animation). |
| `flowbubble.v0.2.0.js` | An older version (no launcher tooltip). |
| `flowbubble.v0.1.0.js` | The first version (English only). |

Each version is also a [GitHub release](../../releases) with the files attached.

SRI hash of `flowbubble.v0.6.0.js`:

```
sha384-E/Np10o05g1pAbbgItoFQGJxz18aA2TjkBYFtxpi9FfWvpwhy8yi3yWLjqUgE1j/
```

## Example

**Live demo:** <https://flixmee.github.io/flowbubble-dist/> ([guest form](https://flixmee.github.io/flowbubble-dist/example/guest-form.html))

The [`example/`](example) folder has two pages you can open without a backend. A mock (`example/mock-backend.js`) answers the widget in the browser, so nothing is sent anywhere.

| Page | Shows |
|---|---|
| [`example/index.html`](example/index.html) | A playground: change the options (language, text, tooltip, Home screen, cover, avatar, links, accent color, position, theme, guest form, your own webhook), see the widget reload with them, and copy the embed code. The options are kept in the URL, so a setup can be shared as a link. The page itself is in English and Vietnamese. |
| [`example/guest-form.html`](example/guest-form.html) | The guest sheet (`data-guest-form="required"`): the visitor's first message asks for their details, and the `guest_required` gate. |

```sh
git clone https://github.com/flixmee/flowbubble-dist.git
cd flowbubble-dist
npx serve .        # or: python3 -m http.server 8000
# then open /example/
```

`mock-backend.js` also documents the request and response shapes your own webhook has to follow.

## Embed

```html
<script
  src="https://your-cdn.com/flowbubble.v0.6.0.js"
  integrity="sha384-E/Np10o05g1pAbbgItoFQGJxz18aA2TjkBYFtxpi9FfWvpwhy8yi3yWLjqUgE1j/"
  crossorigin="anonymous"
  data-webhook="https://your-flowapp-host/api/automation-webhooks/<automation-id>"
  data-title="Support"
  data-greeting="Hi! How can I help you today?"
  data-suggestions="Pricing|Contact|Opening hours"
  data-accent="#6C5CE7"
  defer></script>
```

`integrity` and `crossorigin` are optional. If you use them, the CDN has to send `Access-Control-Allow-Origin`.

### Load from JavaScript

You can also create the script element yourself, for example from a tag manager or after a consent banner. Each `data-*` option becomes a `dataset` property in camelCase (`data-guest-form` → `dataset.guestForm`). The example pages load the widget this way.

```html
<script>
(function () {
  var s = document.createElement('script');
  s.src = 'https://your-cdn.com/flowbubble.v0.6.0.js';
  s.dataset.webhook = 'https://your-flowapp-host/api/automation-webhooks/<automation-id>';
  s.dataset.title = 'Support';
  s.dataset.greeting = 'Hi! How can I help you today?';
  s.dataset.suggestions = 'Pricing|Contact|Opening hours';
  s.dataset.accent = '#6C5CE7';
  s.onload = function () {
    // window.FlowBubble is ready here
    FlowBubble.on('reply', function (e) { console.log(e.text); });
  };
  document.body.appendChild(s);
})();
</script>
```

## Options

| Attribute | Default | Notes |
|---|---|---|
| `data-webhook` | (required) | Must be `https://`. `http://localhost` is allowed for development. |
| `data-title` / `data-subtitle` | `Support` / `Typically replies instantly` | Header text, and the name in the Home screen's "Chat with {title}" card. The default follows the [language](#languages). |
| `data-avatar` | first letter of the title | Image for the round avatar in the chat header and on the Home screen: an `https://` URL, a path on your site, or a `data:image/...;base64,` URL. Square images look best (cropped to a circle). If it fails to load, the letter is shown. Change it later with `FlowBubble.setAvatar(url)`. |
| `data-home` | `on` | `off` hides the Home screen. With it on, the chat opens on a Home screen (cover, heading, the suggestions and links, a "Chat with {title}" card, and Home / Chat tabs) until there is a conversation; then it opens on the chat, which has a back button. |
| `data-cover` | accent color with a big chat icon | Image behind the Home screen heading, tinted with the accent color so the white text stays readable. Same URLs as `data-avatar`; a wide image (about 760×400) works best. If it fails to load, the icon is shown. Change it later with `FlowBubble.setCover(url)`. |
| `data-home-title` / `data-home-text` | `Hi there! 👋` / `AI chat powered by our team – how can we help you?` | Home screen heading and text. The default follows the language. |
| `data-links` | none | Home screen links, `Label=URL` separated by `\|`, e.g. `Help center=https://example.com/help\|Call us=tel:+84976638836`. `https`, `http`, `mailto` and `tel` only, at most 6. They open in a new tab, under the suggestions. |
| `data-greeting` | `Hi! How can I help you today?` | First bot bubble. Supports Markdown-lite. The default follows the language. `off` hides it. |
| `data-tooltip` | none | Text of a small bubble above the launcher, shown 1.5 s after load while the chat is closed. It pops out of the launcher, shows typing dots, then types the text in. Under reduced motion it just fades in. Clicking it opens the chat; opening the chat or pressing × hides it for the rest of the browser session. |
| `data-placeholder` | `Type a message…` | Composer placeholder. The default follows the language. |
| `data-suggestions` | none | Chips under the greeting, separated by `\|`. Up to 6. Also listed on the Home screen, where a tap sends the text. Replies can add their own chips; see [Quick replies](#quick-replies). |
| `data-accent` | `#6C5CE7` | Hex color. |
| `data-position` | `right` | `right` or `left`. |
| `data-theme` | `auto` | `auto`, `light` or `dark`. |
| `data-content-type` | `json` | `text` sends `text/plain`, which skips the CORS preflight. |
| `data-timeout` | `30000` | Request timeout in ms. The minimum is 5000. |
| `data-typewriter` | `true` | Word-by-word reveal of replies. It is always off under reduced motion. |
| `data-storage-key` | `flowbubble` | `localStorage` namespace. Change it to run two widgets on one origin. |
| `data-open` | `false` | Open the panel on load. |
| `data-lang` | browser language | `en` or `vi`: the language of the widget's own text. Also sent as `lang`. See [Languages](#languages). |
| `data-z-index` | `2147483000` | |
| `data-guest-form` | `off` | Asks for the visitor's details (name and phone required, email optional, consent checkbox) before a message reaches the server. `required`: the visitor types freely, and their first message opens a sheet that slides up from the bottom; the message waits in the thread and is sent once they submit. Closing the sheet leaves it as not sent, with Retry. `upfront`: the form sits in the thread before chatting and the composer stays hidden until it is sent (the behavior of `required` before v0.6.0). |
| `data-consent-text` | "I agree that my name and contact details are stored…" | Consent label. The default follows the language. The text is stored with the lead. |

You can also set `window.FlowBubbleConfig = { webhook: "...", ... }` before the script loads. `data-*` attributes take precedence over it.

### Languages

The widget's own text (buttons, the guest form, validation and error messages, screen-reader labels) comes in English (`en`) and Vietnamese (`vi`).

- With no `data-lang`, the widget follows the visitor's browser language. Any language other than Vietnamese gets English.
- `data-lang="vi"` or `data-lang="en"` fixes the language for every visitor. Region codes work too (`vi-VN`).
- The title, subtitle, greeting, placeholder, consent text and Home screen heading and text use the language's built-in text until you set them. A text you set is shown as written, in every language.
- The same value is sent to the webhook as `lang`, so the backend can answer in that language.

### JavaScript API

```js
FlowBubble.open(); FlowBubble.close(); FlowBubble.toggle();
FlowBubble.send("What are your prices?"); // opens the panel and sends
FlowBubble.reset();                       // new session, clears the thread
FlowBubble.setAvatar("https://example.com/logo.png"); // header and Home avatar; "" goes back to the letter
FlowBubble.setCover("https://example.com/team.jpg");  // Home screen cover; "" goes back to the chat icon
const off = FlowBubble.on("reply", ({ text, options, sessionId }) => {});
FlowBubble.on("quickreply", ({ text, index }) => {}); // a quick-reply chip was clicked
// events: ready, open, close, guestform (the guest sheet opened), register, send, reply, quickreply, error, reset
```

### Quick replies

A reply can end with one marker line, and the widget turns it into tappable chips under that message:

```
Which plan are you interested in?
[[QUICK: Starter | Pro | Enterprise]]
```

The marker only counts when it is the last non-whitespace content of the reply. Anywhere else it is shown as plain text. The widget strips it before rendering, and keeps at most 4 unique options (case-insensitive) of up to 40 characters each. Only the latest bot message shows chips, and they go away as soon as the visitor sends anything. Clicking a chip sends its text like a typed message. If that send fails, the chips come back. The `reply` event's `text` comes without the marker, and `options` holds the parsed chips (`[]` when there are none).

