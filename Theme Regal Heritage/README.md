# Regal Heritage — AO3 Work Skin

A Victorian-inspired AO3 Work Skin built around midnight navy, antique gold, and warm ivory. Regal Heritage combines a literary reading environment with an extensive collection of reusable narrative, correspondence, digital-interface, and in-world document components.

The companion HTML file, **`Theme Regal Heritage.html`**, is a standalone browser preview and component catalogue. The CSS file, **`Theme Regal Heritage.css`**, is the stylesheet intended for the AO3 Work Skin editor.

## Design direction

Regal Heritage takes its visual cues from formal bookmaking, archival papers, old correspondence, and the restrained ornament of Victorian-era design. A deep navy surround frames warm paper reading panels. Fine gold rules, double borders, serif typography, and small bronze details give the theme a formal, historical character.

The theme is designed to support both conventional prose and stories that incorporate contemporary or in-world media: letters, messages, phone screens, calls, social posts, browser windows, records, receipts, and other narrative artefacts.

### Colour palette

| Role | Colour | Hex |
|---|---|---|
| Outer background | Deep midnight | `#0B1423` |
| Main navy | Midnight navy | `#111D31` |
| Secondary navy | Royal blue-navy | `#152840` |
| Dark blue accent | Deep slate blue | `#233A5C` |
| Main paper | Warm ivory | `#F7EDDA` |
| Secondary paper | Aged parchment | `#EDDBB8` |
| Light paper | Soft cream | `#FFF8EA` |
| Pale ivory accent | Antique ivory | `#F0D5AF` |
| Gold accent | Royal gold | `#C9A254` |
| Bronze accent | Antique bronze | `#B67A42` |
| Dark bronze | Readable bronze | `#80511F` |
| Burgundy accent | Deep burgundy | `#6E2A33` |
| Muted slate | Slate blue-grey | `#647789` |
| Supporting text | Blue-grey | `#3A4D68` |

The darkest navy and bronze shades are used for small text and borders where stronger contrast is needed. Individual components may introduce restrained accent colours for status, identity, or interface variation.

## Files

- **`Theme Regal Heritage.css`** — the AO3 Work Skin stylesheet. Copy its CSS into the AO3 Work Skin editor.
- **`Theme Regal Heritage.html`** — a standalone HTML preview. It embeds the stylesheet and demonstrates the theme's story styling and reusable components. Open it in a browser to inspect the examples.

The HTML preview is not the file to paste into AO3. The CSS file is the stylesheet; the HTML examples are reusable markup snippets for the body of an AO3 work.

## Installation on AO3

1. Open **Dashboard → Skins → My Work Skins**.
2. Choose **Create Work Skin**.
3. Give the skin a name, such as *Regal Heritage*.
4. Open `Theme Regal Heritage.css` in a text editor and copy the stylesheet contents.
5. Paste the CSS into the Work Skin CSS field and save.
6. Open the AO3 work you want to style and select **Regal Heritage** under its Work Skin setting.
7. Save or preview the work.

To use the special components, copy the relevant HTML structure from the preview or your component snippets into the work's HTML editor. Keep the class names and nesting unchanged unless you also update the CSS.

## Layout and reading experience

- The outer work area uses a deep navy background with restrained inset framing and subtle decorative texture.
- The preface, chapter content, and afterword are presented on warm ivory or parchment-like reading surfaces.
- Main prose uses a traditional serif font stack with generous line spacing.
- Display headings use a more decorative serif stack; metadata and interface labels use smaller, letter-spaced typography.
- Gold and bronze provide rules, borders, ornaments, and emphasis.
- Dark navy surfaces are used for selected digital interfaces, notifications, banners, and official records.
- The stylesheet includes mobile adjustments for reading panels, headings, documents, and interface components.
- The HTML preview includes a component-library presentation with examples grouped by narrative and interface use.

## Component guide

The stylesheet contains a large set of reusable classes. The HTML preview demonstrates many of them in context. The groups below describe the principal component families and their intended use.

### Story structure and literary typography

| Class | Purpose |
|---|---|
| `.do-title`, `.do-subtitle` | Standalone story title and subtitle |
| `.do-epigraph` | Centered epigraph with attribution |
| `.do-meta`, `.do-chip` | Story metadata and compact tags |
| `.do-chapter` | Chapter-heading wrapper |
| `.do-chapter-num`, `.do-chapter-title`, `.do-chapter-sub` | Chapter number, title, and optional subtitle |
| `.do-chapter-orn` | Decorative chapter marker |
| `.do-book` | Book-style paragraph treatment |
| `.do-justify` | Justified prose |
| `.do-dialogue` | Dialogue paragraph spacing |
| `.do-thought`, `.do-thought--loud`, `.do-thought--quiet`, `.do-thought--struck` | Internal thoughts and variations |
| `.do-dropcap`, `.do-dropcap--plain`, `.do-lead`, `.do-leadin` | Drop caps and styled opening lines |
| `.do-pov`, `.do-tag` | Point-of-view and scene labels |
| `.do-flashback`, `.do-memory`, `.do-dream` | Flashback, memory, and dream passages |
| `.do-pull`, `.do-pullquote`, `.do-inline-quote` | Pull quotes and inline quotation treatments |
| `.do-break` and its variants | Decorative scene breaks |
| `.do-note`, `.do-author-note`, `.do-update-note` | Author notes and update notes |
| `.do-content-warning`, `.do-spoiler-note` | Content-warning and spoiler panels |
| `.do-disclaimer` | Compact disclaimer text |
| `.do-letter`, `.do-letter--aged`, `.do-letter--plain`, `.do-letter--wine` | Letter layouts and paper variations |
| `.do-diary`, `.do-diary-page`, `.do-date` | Diary and dated-entry treatments |
| `.do-poem`, `.do-poem-title` | Narrow poem layout and title |
| `.do-frame`, `.do-center` | Framed passage and centered-text helper |
| `.do-hl`, `.do-hl-sea` | Inline highlighting |
| `.do-fnref`, `.do-footnotes`, `.do-endnotes` | Footnote markers and note sections |

### Messaging and digital communication

| Class | Purpose |
|---|---|
| `.do-chat` | General conversation panel |
| `.do-chat--dm`, `.do-chat--sms`, `.do-chat--wa`, `.do-chat--imsg` | Direct-message, SMS, WhatsApp-inspired, and iMessage-inspired variations |
| `.do-chat-head`, `.do-chat-body` | Chat header and message area |
| `.do-chat-who`, `.do-chat-name`, `.do-chat-status` | Contact identity and status |
| `.do-avatar` | Circular avatar or initials marker |
| `.do-day` | Date divider |
| `.do-msg`, `.do-out` | Incoming and outgoing message bubbles |
| `.do-sender`, `.do-sender--1` to `.do-sender--4` | Sender labels and alternate sender treatments |
| `.do-time`, `.do-tick`, `.do-typing` | Message time, delivery marks, and typing indicator |
| `.do-bubble`, `.do-bubble--deleted`, `.do-bubble--sms`, `.do-bubble--typing` | Alternative message bubbles |
| `.do-email` | Email card |
| `.do-email-head`, `.do-email-body` | Email header and body |
| `.do-email-key`, `.do-email-line`, `.do-email-subject` | Email metadata and subject |
| `.do-post` | Social-media post card |
| `.do-post-head`, `.do-post-name`, `.do-post-handle` | Post identity and account details |
| `.do-post-body`, `.do-post-text`, `.do-post-stats` | Post content and engagement details |
| `.do-notify`, `.do-notif` | Notification cards |
| `.do-system`, `.do-alert` | System message and alert treatments |
| `.do-call`, `.do-call--missed`, `.do-calllog` | Call card, missed-call state, and call log |
| `.do-voice`, `.do-voicecard`, `.do-wave` | Voice-message and audio-message treatments |
| `.do-radio`, `.do-ts`, `.do-cs` | Radio/transmission log, timestamp, and callsign |
| `.do-bank` | Bank transaction or account notification |
| `.do-bank-alert`, `.do-bank-dark` | Alert and dark bank-card variations |
| `.do-bank-cr`, `.do-bank-dr`, `.do-bank-amt`, `.do-bank-bal` | Credit, debit, amount, and balance details |

### Phone and app interfaces

| Class | Purpose |
|---|---|
| `.do-ui` | General device/interface wrapper |
| `.do-phone`, `.do-phone--tall` | Phone frame and tall phone layout |
| `.do-screen`, `.do-screen--bramble`, `.do-screen--dusk` | Screen surface and screen colour variations |
| `.do-status`, `.do-status-time`, `.do-status-right` | Phone status bar and status details |
| `.do-batt`, `.do-batt-fill` and fill variants | Battery indicator |
| `.do-signal`, `.do-wifi`-related interface elements | Device signal and connectivity details where shown in the preview |
| `.do-btn`, `.do-btn--accept`, `.do-btn--decline`, `.do-btn--on` | Interface buttons and action states |
| `.do-btn-icon`, `.do-btn-label` | Button icon and label |
| `.do-app`, `.do-app-icon`, `.do-app-name`, `.do-apps` | App icon, app label, and app collection |
| `.do-browser`, `.do-browser-bar` | Browser window and address/control bar |
| `.do-tab`, `.do-tab--on` | Browser or app tab |
| `.do-widget`, `.do-card`, `.do-card-head`, `.do-card-title` | Widgets and interface cards |
| `.do-seg`, `.do-seg--on` | Segmented controls and selected state |
| `.do-choice`, `.do-choice--danger` | Choice and destructive-action controls |
| `.do-result`, `.do-results`, `.do-read` | Search or interface result elements |

### Paper, correspondence, and printed ephemera

| Class | Purpose |
|---|---|
| `.do-letter` and its variants | Personal or formal correspondence |
| `.do-postcard`, `.do-postcard-front`, `.do-postcard-back` | Postcard layouts |
| `.do-postcard-message`, `.do-postcard-address`, `.do-postage`, `.do-postcard-sun` | Postcard message, address, stamp, and decorative details |
| `.do-archive`, `.do-folder`, `.do-file-type`, `.do-file-size` | Archive and file-record elements |
| `.do-article`, `.do-magazine`, `.do-news` | Article, magazine, and newspaper-style content |
| `.do-headline`, `.do-news-headline`, `.do-news-kicker`, `.do-news-deck`, `.do-news-meta` | News headline, kicker, deck, and metadata |
| `.do-news-flash` and related classes | Breaking-news or news-flash card |
| `.do-dateline` | Publication dateline |
| `.do-overheard-prose`, `.do-overheard-narration`, `.do-overheard-kicker` | Overheard speech and accompanying narration |
| `.do-location` | Location label or place detail |
| `.do-quote` and its variants | Quotation cards and quote styling |

### Organisations, records, and official documents

| Class | Purpose |
|---|---|
| `.do-banner` | Large organisation banner |
| `.do-banner-blue`, `.do-banner-red`, `.do-banner-black` | Banner colour variations |
| `.do-banner-name`, `.do-banner-tag`, `.do-banner-est` | Banner name, tagline, and establishment line |
| `.do-brand` | Compact organisation/brand strip |
| `.do-brand-blue`, `.do-brand-red`, `.do-brand-black` | Compact brand variations |
| `.do-brand-mark`, `.do-brand-body`, `.do-brand-name`, `.do-brand-tag`, `.do-brand-ref` | Brand mark, identity, tagline, and reference |
| `.do-doc`, `.do-document` | General document panel |
| `.do-doc-label`, `.do-doc-title`, `.do-docmeta`, `.do-ref`, `.do-sect` | Document label, title, metadata, reference, and section heading |
| `.do-d-brief`, `.do-d-casualty`, `.do-d-chain`, `.do-d-corr`, `.do-d-field`, `.do-d-incident`, `.do-d-intel`, `.do-d-interrog`, `.do-d-inv`, `.do-d-medical`, `.do-d-personnel`, `.do-d-service` | Document border and category variations |
| `.do-dossier` | Definition-list dossier layout |
| `.do-photo` | Photo or image placeholder in a dossier |
| `.do-status` and status variants | Record status labels |
| `.do-redact`, `.do-redact-name`, `.do-redact-block` | Inline, name-level, and block redaction |
| `.do-missing` | Missing-record marker |
| `.do-chainlist` | Chain-of-custody or event list |
| `.do-dist` | Distribution line |
| `.do-class` and `.do-class-*` | Document classification bars |
| `.do-stamp` and `.do-stamp-*` | Compact classification and status stamps |
| `.do-sign` and colour/size variants | Script-like signature text |
| `.do-signature`, `.do-signature-line`, `.do-signature-x` | Signature blocks and signing lines |
| `.do-transcript`, `.do-spk` | Transcript and speaker label |
| `.do-cert` | Certificate-style panel |

### Business, finance, and transactional elements

| Class | Purpose |
|---|---|
| `.do-business-card` | Business card |
| `.do-business-card--front`, `.do-business-card--back`, `.do-business-card--minimal` | Business card layouts |
| `.do-business-mark`, `.do-business-name`, `.do-business-role` | Business identity and role |
| `.do-business-brandrow`, `.do-business-identity`, `.do-business-contact` | Brand, identity, and contact areas |
| `.do-business-tagline`, `.do-business-rule`, `.do-business-footer` | Business card decorative and footer details |
| `.do-receipt` | Receipt with aligned values |
| `.do-invoice` | Invoice-style document |
| `.do-ticket`, `.do-ticket-main`, `.do-ticket-stub` | Ticket and detachable stub |
| `.do-pass`, `.do-pass-class`, `.do-pass-grid` | Pass or access credential |

### Maps, calendars, and information displays

| Class | Purpose |
|---|---|
| `.do-map`, `.do-map-canvas`, `.do-map-info` | Map panel, map area, and location information |
| `.do-pin`, `.do-route-mid`, `.do-road-h`, `.do-road-v` | Map pins, route markers, and road lines |
| `.do-event`, `.do-event-day`, `.do-event-detail` | Calendar or event entry |
| `.do-cycle`, `.do-cycle-label`, `.do-cycle-note`, `.do-cycle-rut` | Cycle or sequence display |
| `.do-story`, `.do-stories`, `.do-story-pick`, `.do-story-label`, `.do-story-text` | Story or selection cards |
| `.do-preview`, `.do-image`, `.do-cover` | Preview, image, and cover elements |

## Variant notes

- **Chat styles:** Start with `.do-chat`, then add one of `.do-chat--dm`, `.do-chat--sms`, `.do-chat--wa`, or `.do-chat--imsg` for the desired interface treatment.
- **Phone mock-ups:** Use `.do-ui` as the device/interface wrapper, then combine the phone, screen, status, and app classes shown in the preview. The `.do-phone--tall` variant is intended for a taller phone composition.
- **Call states:** Use `.do-call` for a call card and `.do-call--missed` for the missed-call variation. The preview demonstrates the call-screen components and controls.
- **Letters:** Choose the default `.do-letter` or add an aged, plain, or wine variation to change the paper treatment.
- **Documents:** Add an appropriate `.do-d-*` class to the document wrapper to distinguish personnel, service, intelligence, brief, field, incident, medical, investigation, interrogation, casualty, chain-of-custody, or correspondence records.
- **Classification:** The `.do-class-*` and `.do-stamp-*` families provide distinct classification and status treatments. Use the matching suffix consistently.
- **Signatures:** Use the signature classes for handwritten-style names and formal signing blocks. Colour and size variants can be combined with the base signature class.
- **Bank cards:** `.do-bank-alert` changes the card to an alert treatment; `.do-bank-dark` switches to a dark surface. These variants may be combined where supported by the markup.
- **Social posts and news:** Use the post identity, body, and statistics elements together. News-flash components are separate from the newspaper/article layout.

The HTML preview is the best reference for exact markup and nesting. Some components require several nested elements, so copying only a class name without its surrounding structure may not reproduce the intended layout.

## Responsive behaviour

The stylesheet includes mobile breakpoints at `max-width: 700px`, `600px`, and `380px`. Depending on the component, these adjustments:
- reduce reading-panel, component-library, and demo padding;
- scale down large headings and display text;
- allow phone and other interface previews to fit the available width;
- widen or adapt message bubbles and cards;
- simplify multi-column or tightly arranged details;
- adjust document, business-card, and correspondence layouts for narrow screens.

The preview is a standalone browser page. AO3's own page layout and CSS sanitisation can affect the final result, so check the selected Work Skin on both desktop and mobile after installation.

## Compatibility and implementation notes

- The stylesheet scopes its work-skin rules under `#workskin` to limit effects to the work content.
- Font declarations use system font stacks and fallbacks. AO3 Work Skins cannot reliably load arbitrary external fonts, so the exact typeface may vary by device.
- The CSS is intended for AO3's Work Skin environment. The standalone HTML preview may include additional layout and demonstration styling for the component catalogue.
- The components use ordinary HTML structures such as `div`, `span`, `p`, `ul`, `ol`, `dl`, `dt`, `dd`, `table`, and `hr`. Preserve the documented nesting and class names when reusing snippets.
- The HTML preview contains sample story passages and fictional interface content to demonstrate appearance; replace the sample text and details with your own story material.
- This README describes the supplied files. It does not claim that the skin has been independently tested or approved by AO3.

## Customisation

- Change the colour values in the CSS to retheme the skin. Update related component variants together so that reading panels, messages, documents, and device interfaces remain visually consistent.
- Adjust the main reading width by changing the `max-width` declarations for `.preface`, `#chapters`, and `.afterword`.
- Adjust reading density through the padding, `font-size`, and `line-height` declarations on those reading surfaces.
- Keep mobile overrides in sync with desktop changes.
- When modifying a component, check its related variants and nested selectors. Many interface elements share common base classes.

## Scope

This README documents the supplied **Regal Heritage** CSS and HTML preview files. It is intended as an installation and component reference, not as a guarantee that every browser or AO3 page configuration will render every component identically.
