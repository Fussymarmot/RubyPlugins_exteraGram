# 💎 RubyPlugins_exteraGram

## 🔎 WHOIS Checker

> Retrieve domain registration information directly from Telegram, via a command or from the message menu.

### ✨ Features

- 🌐 **Domain Information** — domain and registrar details.
- 📅 **Registration Date** — domain creation date and age.
- ⏳ **Expiration Date** — expiration date and remaining time.
- ✏️ **Last Updated** — date of the last domain update.
- 🔐 **Domain Status** — registration status and restrictions.
- 🌍 **DNS Servers** — domain name servers (NS).
- 🔗 **Message Menu** — check a domain from any message that contains a link.
- 🧩 **Subdomain Handling** — `sub.example.com` is automatically reduced to `example.com`.
- 🌐 **Localization** — Russian and English output (auto, ru or en).

### 🚀 Usage

**Command**

```text
.whois example.com
```

The result is sent to the chat. Links, `www.` and paths are cleaned automatically, so `https://www.example.com/page` works too.

**Message menu**

Tap a message that contains a link and choose **Domain whois**. The information opens in a popup and nothing is sent to the chat. If a message has several links, the first three domains are shown.

### ⚙️ Settings

| Option | Description |
| --- | --- |
| Output language | Auto, Русский or English |
| Break links in output | Domains in the result won't be clickable |
| Show name servers | Show or hide the NS list |
| Show statuses | Show or hide domain statuses |
| Request timeout | Whois server timeout in seconds (2–30) |
| Message menu item | Show or hide the item in the message menu |


## 💖 Charm Messages

> Cute and animated styling for outgoing messages — configured entirely from the plugin settings, without chat commands.

### ✨ Features

- 🎞 **Animations** — the message is sent once and then edited frame by frame: typing, hearts and dots.
- 💕 **Cute styles** — hearts, kaomoji and star patterns.
- 🖼 **Text effects** — pick-me, wide letters, small caps, zalgo and reverse.
- 🔗 **Links stay intact** — links, @mentions, hashtags, inline code and message formatting are never changed: only the rest of the text is styled, with decorations added around.
- 🌍 **Bilingual settings** — Auto (follows the app language), Русский or English.
- 📖 **Built-in guide** — every style has a description and a live example right in the settings.
- ⚙️ **Settings only** — one switch, a style, and the animation speed.
- 📌 **Chat menu shortcut** — an optional switch adds a Charm Messages item to the chat three-dot menu.
- 🛡 **Safe limits** — animations are skipped in secret chats and for scheduled messages, very long texts are sent unchanged, and messages that look like bot/plugin commands (`.whois`, `/start`) are not touched.

### 🚀 Usage

Open **Plugins → Charm Messages**, choose a style and turn on **Style messages**. The selected style is then applied automatically to every outgoing text message. Turn the switch off to send messages as typed.

- **Animation** — a placeholder message is sent and edited frame by frame; the last frame is the clean original text.
- **Cute style / Text effect** — the text is decorated before sending.

Settings:

| Setting | Description |
|---------|-------------|
| Style messages | Applies the selected style to all outgoing messages. Off by default. |
| Style | The style itself. Tap the style groups below the settings to see descriptions and examples. |
| Animation speed | Fast (~0.7 s), Normal (~1.1 s) or Slow (~1.8 s) between frames. |
| Chat menu shortcut | Adds a Charm Messages item to the chat three-dot menu; it opens these settings. |
| Language | Auto, Русский or English. |

### 🔗 Links and formatting

Styles never break what makes a message work. The plugin keeps these parts exactly as written:

- links (`https://…`, `t.me/…`, `www.…`) and hidden-link text;
- `@mentions` and `#hashtags`;
- `inline code` and any text with Telegram formatting (bold, italic, spoiler, etc.).

How each kind of style treats them:

- **Cute styles and pick-me** add their decorations around the whole message, so the text and its links stay untouched inside.
- **Wide, small caps, zalgo and reverse** change only the plain text between protected parts. Spaces next to a link are kept, so a link is never glued to the neighbouring word.
- **Animations** send plain text, so they are skipped when a message has real Telegram formatting (for example a hidden link or bold text). A link typed as plain text is fine.

### 🎞 Animations

| Style | Description |
|-------|-------------|
| Typing / Печать | Types the text letter by letter. |
| Hearts / Сердечки | Cycles white, pink and red hearts around the text. |
| Dots / Точки | Shows a loading hourglass and growing dots after the text. |

Animations edit one message instead of sending new ones. They are skipped in secret chats, for scheduled messages, for messages with Telegram formatting and for texts longer than 500 characters.

### 💕 Cute styles

| Style | Description |
|-------|-------------|
| Cute | Hearts and a kaomoji around the text. |
| Kawaii | Sparkles and a kaomoji. |
| Stars | Star patterns around the text. |

Short one-line messages (up to 24 characters) get an inline decoration; longer messages get a header and a footer so the text itself is not altered.

### 🖼 Text effects

| Style | Description |
|-------|-------------|
| Pick-me / Пикми | Adds hearts, sighs and shy prefixes or suffixes in the plugin's language (RU/EN); long phrases may get an “...” pause. |
| Wide | Turns Latin letters into fullwidth characters and adds thin spaces after other letters. |
| Smallcaps | Replaces Latin letters with small capitals. |
| Zalgo | Adds random combining marks in one of four modes: chaos, rise, drown or strike. |
| Reverse / Реверс | Reverses the character order of each line. |

Decorated text is kept inside Telegram's message length limit. Very long messages (over 3500 UTF-16 units) are sent without styling, and so is any message whose styled result would not fit. If Telegram starts rate-limiting edits, choose a slower animation speed.


## 🏷 Tag All

> Mention everyone in a group with a single command — quickly gather your chat.

### ✨ Features

- 📣 **One command** — `.tagall` mentions all group members.
- ✍️ **Custom text** — add your own call-to-action after the command.
- 🧷 **Default header** — set the text that goes above the mentions, with a `{count}` placeholder for the number of members.
- 👥 **All member types** — works in basic groups and supergroups.
- 🧩 **Reliable mentions** — uses Telegram mention entities, so users without a username are mentioned too.
- 🔀 **Mention format** — `@username` when available, or always the name as a profile link.
- 📦 **Long member lists** — the message is split into several parts when it does not fit into one message.
- 🧹 **Clean mentions** — skips yourself and deleted accounts; bots are skipped by default.
- 🚫 **Exclusions** — leave chosen members out by `@username` or ID.
- 🔔 **Private errors** — errors are shown only to you as a popup instead of being posted to the chat.
- 🌐 **Localization** — Russian and English (auto, ru or en).

### 🚀 Usage

```text
.tagall
.tagall Meeting in 5 minutes!
.tagall Everyone ({count} people), please check the pinned message
```

Without extra text, the message starts with the default header (`📢` unless you change it in the settings). Text written after the command always overrides the default header.

### ⚙️ Settings

| Option | Description |
| --- | --- |
| Language | Auto, Русский or English |
| Default header | Text above the mentions; empty means no header; `{count}` is replaced with the number of members |
| Mention format | `@username` if available, or always the name with a profile link |
| Skip bots | Leave bots out of the mentions (on by default) |
| Excluded members | `@username` or ID, comma-separated |
| Mentions per message | 10 to 100, default 90 (Telegram limit is 100) |
| Delay between messages | Pause in seconds between parts of a long list, default 0.7 |
| Maximum members | Limit per invocation, default 1000 |
| Send errors to the chat | Off by default: errors are visible only to you |


## 🎁 Visual Gift

> Add a gift message to a private chat that only you can see — nothing is sent, no Stars are spent and the other person is not notified.

### ✨ Features

- 👁 **Local only** — creates a service gift message rendered by Telegram as a regular or NFT gift; it exists only on your device.
- 🎁 **Regular gifts** — catalog grid with thumbnails, multi-select and a local cache; also loads gifts missing from the store from your own profile, the chat partner's profile or any `@username` / ID.
- 💎 **NFT gifts** — assemble a gift from a `t.me/nft/…` link with number, model, backdrop, pattern, custom backdrop colors, supply, price, currency and caption.
- 💰 **Price and currency** — set a custom price in USD, EUR, RUB or UAH, or convert the gift's original price using current exchange rates.
- 🔁 **Batch sending** — send several selected gifts and copies of each with a delay before the first one and an interval between gifts.
- 🧾 **Order** — send selected gift types one by one (**Type by type**) or alternating between them (**Round robin**).
- 💬 **Messages** — leave the comment empty or add one message for all gifts, or a different message for each gift.
- 🎭 **Sender direction** — show the gift as sent by the chat partner or by you; in Saved Messages choose any sender by ID or `@username`.
- ✨ **Effects** — auto scroll to the new gift, confetti fireworks and an optional automatic NFT gift sheet.
- 🧹 **Cleaning up** — remove plugin-created gifts from the current chat with the **Clear** button or from all chats in the settings.
- 🌐 **Localization** — Auto (follows the app language), Русский or English.
- ⚙️ **Chat menu toggle** — hide or show the **Visual Gift** item in the chat three-dot menu.

### 🚀 Usage

1. Open a private chat (Saved Messages works too) and tap **⋮ → Visual Gift**.
2. Choose the **Regular** or **NFT** tab.
   - **Regular:** tap gifts to select them. A selected gift gets a number and can be tapped again to deselect it. Use the `@username` field and the search button to load gifts from another user's profile.
   - **NFT:** paste the gift link and optionally fill in number, model, backdrop, pattern, colors, supply, price and caption fields.
3. Choose the sender direction:
   - **From them** — the gift appears as sent by the chat partner to you.
   - **From me** — the gift appears as sent by you to the chat partner.
   - In **Saved Messages** there is no chat partner, so the **From** field must contain the sender's ID or `@username` for incoming gifts.
4. Set **Of each**, **First delay** and **Interval** in the sending row.
5. Fill in the message field(s) if needed.
6. Tap **Send**. The gift message appears in the chat on your side only.

### ⚙️ Settings

| Option | Default | Description |
| --- | --- | --- |
| Language | Auto | Auto, Русский or English |
| Save message to database | On | Keeps the gift after reopening the chat; when off, it lives only until the chat is reopened |
| Gift thumbnails in the list | On | Show gift images in the regular grid; turn off to use emoji fallback |
| Open NFT gift sheet immediately | On | After adding an NFT gift, open its details sheet automatically |
| Confetti | On | Play the fireworks effect after adding a gift |
| NFT owner avatar | Off | On: show the owner's avatar in the NFT details; off: show only the owner's name |
| Chat menu item (⋮) | On | Show the Visual Gift item in the chat three-dot menu; applies immediately |
| Show raw server response | Off | Debug popup with NFT supply, price, wallet address and regular gift build details |
| Clear all gifts | — | Delete plugin-created gifts in all chats after confirmation |

### 🎁 Regular gifts

- The catalog is requested from Telegram and cached locally in `visual_gift_cache.txt`, so gifts that later disappear from the store remain selectable.
- When the dialog opens, the plugin also checks your profile and the chat partner's profile for saved gifts and adds any that are missing from the catalog.
- The search row accepts `@username`, a numeric user ID or a profile link; their gifts are added to the list and cached. Up to 20 pages of 100 saved gifts are requested per profile.
- Gift numbers are calculated automatically from availability: `total - remaining + 1` for the first copy, then incremented and capped at the total supply.
- You can select several gift types; use **Type by type** or **Round robin** to choose how the copies are ordered.

### 💎 NFT gifts

- **Gift link** — `t.me/nft/…` link, slug or full gift reference. The number is taken from the link if the **Number** field is empty.
- **Model / Backdrop / Pattern** — links to donor gifts; the matching attributes are copied from them.
- **Custom backdrop colors** — hex values for center, edge and pattern colors (optional).
- **Supply** — **Issued** and **Total supply** override the gift's values when filled.
- **Price** — optional custom price; when empty, the server price is converted to the selected currency. Exchange rates are cached for one hour and loaded from open.er-api.com with a fallback to exchangerate-api.com.
- **Caption** — separate templates for incoming (`If sent to you`) and outgoing (`If you send it`) gifts. `{name}` is replaced with the user's name and turned into a profile link; clear the field to keep Telegram's default caption.
- The last used NFT parameters are saved and restored the next time the dialog opens.

### 🧹 Clearing gifts

- **Clear** in the dialog footer removes plugin-added gifts for the current chat after confirmation.
- **Clear all gifts** in the plugin settings removes them from every chat.
- The plugin tracks the IDs of messages it creates in its settings. Clearing also scans the local message database for negative-ID gift service messages (`mid < 0`) created by the plugin, removing untracked old gifts as well.
- After clearing the current chat, the plugin tries to reopen it so the removed messages disappear from the screen; otherwise a toast asks you to leave and reopen the chat.

**Requires ExteraGram 13.1.1 or newer.**


**Made for ExteraGram.**
