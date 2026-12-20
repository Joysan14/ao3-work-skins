# Bramble & Ink, Blueberry / Lilac Edition: Guide and Changelog

Joy San · AO3 Work Skins
**Version 2.2 · 2026-12-19**

Files in this release:

| File | What it is |
|---|---|
| `Theme_Bramble_Berry.css` | The Work Skin. Paste into AO3 (Dashboard, Skins, Create Work Skin). |
| `Theme_Bramble_Berry.html` | The field guide: every component rendered, with a "Show AO3 HTML snippet" block for the new ones. Open in a browser. |
| `Theme_Bramble_Berry_Guide.md` | This file. |

All selectors are scoped to `#workskin`. Class prefix is `do-`. No `@media`, no `!important`, no custom properties, no `gap`, no flex or grid.

---

## 1. What changed

**Consistency**
- Fonts: 20+ font stacks became five, one per role.
  - `prose` (Iowan Old Style, Palatino, Georgia): narration, letters, articles
  - `display` (Cormorant Garamond, Garamond, Georgia): titles, epigraphs, headlines
  - `sans` (system UI stack): interface text, labels, metadata
  - `mono` (Courier Prime, Courier New): logs, receipts, typewriter
  - `hand` (Bradley Hand, Segoe Print, cursive): notes, diaries, postcards
- Boxes: three widths (narrow 22em, base 30em, wide 38em), four shadows (chip, soft, card, raised), a short radius scale, and one outer margin (`1.75em auto`) for boxed components.
- The header comment in the CSS lists the roles, tiers and palette.

**Redundancy**
- Duplicated rules merged where that is safe, `@media` blocks removed, four `!important` removed.
- Numbers, counted the same way on all three files:

| | Uploaded .css | HTML-embedded CSS | Now (v2.2) |
|---|---|---|---|
| Font stacks | 20 | 22 | 6 (5 plus `inherit`) |
| Distinct box-shadows | 34 | 37 | 14 |
| Distinct border-radius values | 32 | 34 | 15 |
| Distinct max-widths | 27 | 27 | 12 |
| Selectors defined more than once | 98 | 118 | 86 |
| `@media` blocks | 4 | 7 | 0 |
| `!important` | 4 | 4 | 0 |
| Rules | 779 | 835 | 887 |

The rule count rose slightly because rules for the new components were added (time markers, voices, leaflet, brochure, phone layout, message avatars and typing bar); about 90 old rules were merged away. The 86 repeated selectors are mostly deliberate: a base rule plus a colour or variant rule that cannot be merged without changing which rule wins.

**New: distinct formats** (section 02 Voices)
**New: time markers** (section 03 Time)
**New: leaflets and brochures** (section 14)
**New in v2.2: messaging** (section 09): time on every message, avatars, typing bar. See "Messaging" below.

---

## 2. Voices and formats

Use a different format for each kind of voice. A thought should never look like a quotation.

| Format | Class | Looks like | Use for |
|---|---|---|---|
| Inner thought | `do-thought` | italic, plum | what a character thinks |
| Quiet thought | `do-thought do-thought--quiet` | smaller, soft grey | a half-formed thought |
| Loud thought | `do-thought do-thought--loud` | bold italic, damson | a thought that cannot be ignored |
| Struck thought | `do-thought do-thought--struck` | italic, struck through | a thought taken back |
| Monologue | `do-monologue` | upright, bilberry blue | a character rehearsing or planning, spoken in the head |
| Whisper | `do-whisper` | small caps, plum | quiet speech |
| Shout | `do-shout` | bold capitals, damson | loud speech |
| Signed speech | `do-signed` | `‹ ›` marks, cherry | sign language |
| Inline quote | `do-inline-quote` (+ `--berry`, `--plum`, `--plain`) | italic, damson | quoting a source inside a paragraph |
| Block quote | `blockquote.do-quote` (+ existing variants) | left rule | longer quoted passage |
| Plain quote | `blockquote.do-quote--plain` | upright, no italics | a quote that should not look literary |
| Verse quote | `blockquote.do-quote--verse` | italic, centred | lines of verse (use `<br>` for line breaks) |

Paste examples (all go inside a normal paragraph):

```html
<p>She looked at the door. <span class="do-thought">Of course. Pretend that fixes anything.</span></p>
<p><span class="do-whisper">"If they hear us, it is over."</span></p>
<p><span class="do-signed">I never wanted this.</span> she signed, and then again, slower.</p>
```

Important: `do-thought`, `do-monologue` and `do-whisper` are `<span>`s. Put them inside a `<p>`, never loose inside a `<div>` (see section 6).

---

## 3. Time markers

Every marker is one `<p>`. Do not put it inside another `<p>`.

| Marker | Class | Looks like |
|---|---|---|
| Time jump | `do-timejump` | small caps, rules either side |
| Soft jump | `do-timejump do-timejump--soft` | italic display, dashes either side |
| Counted jump | `do-timejump do-timejump--count` | large number over a small unit |
| Clock | `do-timejump do-timejump--clock` | mono, tinted bar |
| Stamp | `do-timejump do-timejump--stamp` | boxed date |
| Dateline | `do-timestamp` | date, time, place on one line |
| Log entry | `do-timestamp do-timestamp--log` | mono, left bar, tinted |
| Scene title | `do-timestamp do-timestamp--title` | centred display, double rules |
| Right-aligned | `do-timestamp do-timestamp--right` | right-aligned dateline |

Parts inside a timestamp: `do-timestamp-date`, `do-timestamp-time`, `do-timestamp-place`. Parts inside a counted jump: `do-timejump-num`, `do-timejump-unit`.

```html
<p class="do-timejump">Three days later</p>

<p class="do-timejump do-timejump--count"><span class="do-timejump-num">12</span><span class="do-timejump-unit">days later</span></p>

<p class="do-timestamp"><span class="do-timestamp-date">Friday</span> · <span class="do-timestamp-time">7:42 AM</span> · <span class="do-timestamp-place">Yogyakarta</span></p>
```

---

## 4. Leaflets and brochures

Assumption: "leaflet" means a printed flyer or pamphlet. If you meant something else (for example a botanical leaf, or a newsletter), tell me and I will adjust.

**Flyer: `do-leaflet`** (one sheet, 30em)

| Part | Class |
|---|---|
| Sheet | `<div class="do-leaflet">` (variants: `do-leaflet--notice` damson, `do-leaflet--event` blueberry) |
| Header strip | `p.do-leaflet-kicker` |
| Title | `p.do-leaflet-title` |
| Subtitle | `p.do-leaflet-sub` |
| Body | `p.do-leaflet-body` |
| Detail row | `p.do-leaflet-row` with `span.do-leaflet-key` for the label |
| Call to action | `p.do-leaflet-cta` |
| Footer line | `p.do-leaflet-foot` |
| Tear-off tabs | `p.do-leaflet-tabs` containing `span.do-leaflet-tab` |

```html
<div class="do-leaflet do-leaflet--event">
<p class="do-leaflet-kicker">One night only</p>
<p class="do-leaflet-title">Open Mic</p>
<p class="do-leaflet-sub">Poems, songs and unfinished things</p>
<p class="do-leaflet-body">Bring a page. Read it aloud or hand it to someone braver.</p>
<p class="do-leaflet-cta">All welcome</p>
<p class="do-leaflet-foot">Please take one and pass it on.</p>
</div>
```

**Brochure: `do-brochure`** (38em). Panels are stacked, one under the other, separated by a dashed fold line. Panels side by side would need `@media` or flex, which AO3 does not allow. Panel classes: `do-brochure-panel`, with `--first`, `--cover` (dark), `--back`. Text classes: `p.do-brochure-label`, `p.do-brochure-title`, `p.do-brochure-text`.

---

## Messaging (v2.2)

Every chat format now has the same three parts: a **time on each message**, an **avatar next to each incoming message**, and a **typing bar** under the conversation. The formats still look different (SMS, iMessage, WhatsApp, group, social DM, typing and reply, voice and attachment); the parts are shared.

**Message with time and avatar (incoming)**

```html
<div class="do-row do-row--in">
<p class="do-avatar">J</p>
<p class="do-bubble">Are you still coming tonight?<span class="do-meta">9:14 AM</span></p>
</div>
```

**Message (outgoing)**: same, without the avatar, and `do-row--out`:

```html
<div class="do-row do-row--out">
<p class="do-bubble">I said I would, didn't I?<span class="do-meta">9:15 AM</span></p>
</div>
```

**Typing bar**: a direct child of `do-chat`, after `do-chat-body`:

```html
<p class="do-composer">Text message<span class="do-composer-send">&#8593;</span></p>
```

- **Time:** put the time in a `<span class="do-meta">` at the end of the bubble. It does not wrap. For WhatsApp-style ticks put `<span class="do-ticks">&#10003;&#10003;</span>` inside the same span (`do-ticks do-ticks--read` for the read colour). SMS and iMessage samples use 12-hour time, WhatsApp and group use 24-hour. That is a content choice, not a rule.
- **Avatar:** `<p class="do-avatar">` holding one letter or emoji. It must be a `<p>`: AO3 wraps a loose `<span>` in a `<p>` and that breaks the row. In group chats add `do-avatar--1` to `--4` so each person keeps a colour; they match `do-sender--1` to `--4`. Outgoing avatars are supported (`do-row--out` puts it on the right) but the samples leave them out, as real apps do.
- **Typing bar placeholder:** the text shows what the app says in an empty box: "Text message" (SMS), "iMessage", "Message" (WhatsApp and group), "Message…" (social DM). Change the words freely.
- **Typing in progress:** add `do-composer--draft` to show typed text with a cursor, for example `<p class="do-composer do-composer--draft">Coming down now<span class="do-composer-send">&#8593;</span></p>`. The typing-indicator sample also sets the header status to "typing…" and shows the three-dot bubble.
- **New classes in v2.2:** `do-avatar--1`, `--2`, `--3`, `--4`, `do-composer-send`, `do-composer--draft`. `do-avatar`, `do-meta` and `do-composer` already existed; their look inside chats is now set by `#workskin .do-chat ...` rules, so the same class names elsewhere (social posts, headers) are unchanged. Checked: all 12 avatars outside chat rows render identically to v2.1.
- **Old markup still works.** A chat without avatars, times or a typing bar keeps rendering; the new parts are additions.

---

## 5. Class status

**New in v2.0 (40 classes):** everything in sections 2 to 4 that is not listed below, plus the `do-leaflet*`, `do-brochure*`, `do-timejump*` and `do-timestamp*` families.

**Existing classes whose look changed on purpose** (the point of "distinctive formats"):
- `do-thought`: was grey or inherited colour, now plum. `--quiet`, `--loud`, `--struck` follow.
- `do-monologue`: was italic like a thought, now upright bilberry blue so the two are no longer identical.

**Existing classes whose behaviour changed because of AO3 limits:**
- Mobile padding on the page container, note panels, quotes and business cards: the old `@media (max-width: 600px)` rules are gone. AO3 flattens `@media` into unconditional rules, so those "mobile" values would have applied on desktop too. Desktop values were kept. Phones now get the desktop padding.
- `.do-content-warning-title`: flex and `gap` replaced with an inline-block mark. Looks the same.
- `.do-spoiler-note`: `font: italic .84em/1.6 Georgia` split into separate properties.
- `.do-sig` (letter signature) and the phone signal bars were sharing a class name. The phone bars are now scoped to `.do-signal .do-sig`, so the letter signature is no longer overridden.

**No class from the uploaded files was removed.** Checked by script: every class defined before is still defined.

---

## 6. AO3 notes

- **Text must be in a `<p>`.** AO3's HTML cleaner wraps loose text or a `<span>` placed directly inside a `<div>` in a `<p>`, which breaks layout. In the field guide, ten label classes (author-note label, update-note label, overheard labels, gossip masthead and similar) were changed from `<span>` to `<p>`; their CSS now targets `p.do-...`. If you already published works using the old `<span>` markup, they will still look acceptable but are not the intended form.
- **Not changed, flagged:** some older components still have a `<span>` or text directly in a `<div>` in their sample HTML: `do-postcard-message`, `do-postcard-sun`, `do-tape`, `do-widget`, `do-video-self`, the `do-map-canvas` shapes, and the news-flash photo. AO3 may rewrite these. [verify] on a live work. (`do-image` inside the message attachment sample was fixed in v2.2 by wrapping its text in a `<p>`; other uses of `do-image` were not touched.)
- **Paragraph rules on AO3 are stricter than in the field guide.** Story text sits inside `.userstuff`, and `.userstuff p+p` and `.do-book p+p` are more specific than a single class. The new time markers and `.do-book--open` carry guards for this and were tested inside a `#workskin > #chapters > .userstuff` structure.
- **Shared class names.** These names are used by more than one component: `do-label`, `do-tag`, `do-wave`, `do-meta`, `do-stamp`, `do-status`, `do-tick`, `do-time`, `do-sender`, `do-avatar`, `do-note`, `do-redact`, `do-image`, `do-preview`. Several are already handled by scoped overrides. Do not reuse them on their own for new work.
- `do-overheard--fragments` is used in the HTML but has no CSS. It was already like this.
- **Colour.** The reading surface sets its own light paper (`#FAF7FC`) and ink, so the new colours do not depend on a reader's dark mode while the skin is on. With the skin off, none of the classes apply and the text is plain.

---

## 7. What was tested

Tested here:
- **AO3 rules, static.** A Python port of AO3's CSS cleaner, built from AO3's own `config.yml` and `css_cleaner.rb` (fetched from the source repository), was run on the new CSS: 0 problems. The same check on the previous version found 15 (one `gap`, one `/` inside a `font` shorthand, 13 `@media` wrappers). The port passed 14 sanity tests against known-bad input.
- **AO3 HTML, static.** All 19 "Show AO3 HTML snippet" blocks use only AO3-allowed tags and attributes, with no loose text or inline elements directly in a `div`.
- **Class parity.** No old class removed; every class used in the field guide is defined (except `do-overheard--fragments`, above).
- **Rendering.** Chrome, at 390, 768 and 1280 px: no horizontal page scroll at any width. The only overflowing element is the decorative water shape in the map card, which is clipped by its card.
- **Regression.** Computed styles of every shared element, old against new, at 1280 px. Differences are limited to fonts, shadows, radii, widths and margins (the consistency work), plus the thought and monologue changes above. Two regressions I introduced along the way were found by this and fixed: `do-inline-quote--plain` and `--berry` were being overridden, and the minimal business card's contact text had lost its dark colour.
- **Contrast.** Computed WCAG ratios for every text element in the three new sections. All pass AA (4.5:1) except text that was already low: the "Usage:" note class `do-pov-note` (4.07:1, unchanged from before) and the intentionally redacted text. The timestamp time in the log variant was 4.42:1 and was darkened to 5.9:1.
- **Inside AO3's real structure.** New components rendered inside `#workskin > #chapters > .userstuff` and `.do-book`: margins and indents hold.

Not tested:
- **Nothing was uploaded to AO3.** AO3's own validator is the final authority. Upload the CSS to a new Work Skin and read any error before using it on a work. A static scan is not a pass.
- Real devices; only Chrome was used. Safari and Firefox were not.
- How the fonts look where they are not installed: the stacks fall back to Georgia, Arial or Courier. Cormorant Garamond and Courier Prime only appear if the reader's device has them.
- Readers who turn off creator styles or use a site skin with the skin on.

---

## 8. Changelog

**2.2 · 2026-12-19: messaging**
- Added: a time (`do-meta`) on every message in every chat format; an avatar (`<p class="do-avatar">`) on every incoming message; a typing bar (`do-composer`) under every chat, each with its app's placeholder; a send button (`do-composer-send`); a typed-text variant with cursor (`do-composer--draft`); four group avatar colours (`do-avatar--1` to `--4`).
- Consistency: one avatar size, one time style and one typing-bar shape across all seven chat formats. Time and ticks no longer wrap onto a second line. Attachment cards inside a bubble have a fixed width so the file name stays on one line.
- Group chat bubbles are a little narrower (about 12 px) because the avatar takes room. This is the only change to existing chat layout.
- Fixed in the field guide only: the attachment sample put loose text and a `<br>` directly in a `div`; it now sits in a `<p>`.
- No class names removed or renamed. Existing chat markup without the new parts still renders.
- Checked: AO3 cleaner port, 0 problems (887 rules). All 19 field-guide snippets pass the allowed-tag check. Chrome at 390, 768 and 1280 px: no page overflow, no wrapped times. Computed styles old against new: only chat elements differ; avatars outside chats identical. Message text contrast at least 4.6:1 (lowest: group/DM outgoing time on the rose bubble). Not tested: AO3 upload, Safari, Firefox, real devices, how AO3 renders the new markup inside `.userstuff` for the avatar rows [verify].

**2.1 · 2026-12-19: phone screens**
- Proportions: the phone was about 1.5:1 (height to width), which read as a tablet. It is now about 2:1, like a current phone. AO3 has no `aspect-ratio`, so the height comes from a zero-width floated `:before` with percentage padding on `.do-screen`. Content taller than that still makes the screen taller.
- Frame: thinner bezel, larger corner radius, and a camera island (`.do-phone:after`).
- Status bar: now clears the island. The shared `do-status` class was adding pill styling (wide letter-spacing, uppercase) to the phone's status bar; that is reset on phone screens only. The lock-screen sample no longer prints the word "Wi-Fi", to match the other five screens.
- Layout: home indicator, home-screen dock, lock-screen hint and shortcuts, and call buttons are pinned to the bottom of the screen. The video-call picture is taller.
- Fixed: `.do-screen.do-call` picked up the old call-card class (border, margin, 22em width), which drew an inner rectangle and a dark band on the incoming and missed call screens. Overridden on screens only; the standalone call card is unchanged.
- No class names changed; no HTML changes needed in works already using the phone classes. New markup: none.
- Checked: AO3 cleaner port, 0 problems (865 rules). Chrome at 320, 390 and 1280 px: all six phones 2.0:1, no page overflow, island clear of the status icons. Computed styles old against new: only phone elements differ. Phone text contrast at least 5:1 (against each element's solid background colour; text over the screen gradients was measured against the gradient's base colour). Not tested: AO3 upload, Safari, Firefox, real devices.

**2.0 · 2026-12-19**
- Source: the HTML's embedded CSS (a superset of the uploaded .css, which was older), minus the preview shell.
- Added: voices and formats, time markers, leaflet and brochure.
- Consolidated: fonts to five stacks, box widths to three tiers, shadows and radii to short scales, outer margins to one value.
- Removed: all `@media` blocks, all `!important`, flex and `gap`, the `font` shorthand with `/`.
- Fixed: `.do-sig` collision, `.do-book--open` indenting the second paragraph, specificity of paragraph-based labels.
- Field guide: sections renumbered 00 to 14 in reading order, navigation rebuilt (the Overheard section was missing from it), the overheard gossip section moved after Messaging, the old "Inner thoughts" card replaced by the Voices section, footer labelled with the version.
- Not changed: class names, `#workskin` scoping, palette.
