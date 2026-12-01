# Theme: Bramble & Ink

**Bramble & Ink** is a literary-style AO3 Work Skin built around a softer, more atmospheric palette of blueberry, plum, mulberry, lilac, and soft pink. Pale lavender-white reading surfaces keep long-form fiction comfortable to read, while deep violet framing and berry accents give the theme its identity. Its visual direction combines the feeling of a carefully kept book with the visual language of modern personal records and digital communication.

## Preview

Open **`Bramble_and_Ink_Blueberry_Lilac_Preview.html`** in a web browser. The preview is a standalone demonstration of the theme. It includes a sample AO3 work page, chapter text, and a component field guide showing the custom story elements and interface-style layouts.

The preview is a local demonstration, not an AO3 page. It includes the stylesheet in the HTML file, so the CSS and HTML do not need to be linked externally. Google Fonts may be requested for the display typography; if you are offline, the browser will use the fallback fonts.

## Files

| File | Purpose |
|---|---|
| `Bramble_and_Ink_Blueberry_Lilac.css` | The AO3 Work Skin stylesheet to paste into AO3. |
| `Bramble_and_Ink_Blueberry_Lilac_Preview.html` | A standalone browser preview of the theme and its custom formatting elements. |
| `README_Bramble_and_Ink.md` | Theme overview, installation instructions, palette, and class reference. |

## Visual direction

| Colour | Hex | Role |
|---|---|---|
| Deep blueberry | `#24204A` | Main dark framing and signature background |
| Plum | `#49345F` | Secondary dark surfaces and structural accents |
| Mulberry | `#62436F` | Borders, emphasis, and decorative details |
| Berry | `#A64D78` | Highlight accents and selected details |
| Lilac | `#B9A7D0` | Soft decorative accents and supporting surfaces |
| Soft pink | `#E8BFD0` | Gentle highlights and selected component details |
| Pale lavender | `#EEE8F5` | Light interface and component surfaces |
| Bloom paper | `#FAF7FC` | Main reading surfaces |
| Muted violet-grey | `#655D78` | Secondary text and subdued details |
| Deep ink | `#29243A` | Main text on light reading surfaces |

The palette is intentionally distinct from the oxblood, forest, parchment, and antique-gold direction of ABOverse. Bramble & Ink uses a cooler blueberry-and-lilac foundation with berry and pink accents.

## Install on Archive of Our Own

1. Open **AO3 → My Dashboard → Skins**.
2. Choose **Create Site Skin**.
3. Give the skin a name, such as **Bramble & Ink**.
4. Paste the full contents of `Bramble_and_Ink_Blueberry_Lilac.css` into the CSS field.
5. Save the skin.
6. If you want to use it as your default reading appearance, select **Use** on the saved skin. You can also select it from the Skins page when needed.

AO3's skin editor is the source of truth for compatibility. The standalone preview demonstrates the CSS in a regular browser, but AO3 may render some interface elements differently.

## Custom formatting classes

The stylesheet includes optional classes for formatting content inside a work. Add the relevant class to an HTML element in your work, using AO3's supported HTML editor. The examples in the preview demonstrate how these classes can be combined. The complete styling is defined in the CSS.

| Class | Intended use |
|---|---|
| `do-book`, `do-first` | Book-like paragraph treatment and first-paragraph styling |
| `do-title`, `do-subtitle`, `do-chapter-title`, `do-chapter-num` | Story, section, and chapter headings |
| `do-epigraph`, `do-pullquote`, `do-caption` | Quotations, pull quotes, and captions |
| `do-dropcap`, `do-dropcap--plain` | Decorative or plain first-letter treatment |
| `do-pov`, `do-byline`, `do-dateline` | Point-of-view markers, bylines, and datelines |
| `do-thought`, `do-thought--quiet`, `do-thought--loud`, `do-dialogue`, `do-monologue` | Inner thoughts, dialogue, and internal monologue |
| `do-flashback`, `do-memory`, `do-dream` | Visually distinguish shifts in time, recollection, and dreams |
| `do-break`, `do-break-line`, `do-break-dots`, `do-break-tide` | Decorative scene breaks |
| `do-note`, `do-note--blue`, `do-warn`, `do-disclaimer` | Notes, alternate note styles, warnings, and disclaimers |
| `do-letter`, `do-letter--aged`, `do-letter--plain`, `do-letter--wine`, `do-postcard`, `do-diary`, `do-poem` | Letters, postcards, diary entries, and poems |
| `do-chat`, `do-chat--sms`, `do-chat--imsg`, `do-chat--wa`, `do-chat--dm` | General chat, SMS, iMessage, WhatsApp, and direct-message layouts |
| `do-bubble`, `do-msg`, `do-typing`, `do-react`, `do-voicecard`, `do-attach` | Message bubbles, typing indicators, reactions, voice messages, and attachments |
| `do-email`, `do-email-head`, `do-email-body`, `do-email-sig`, `do-formal` | Email and formal correspondence layouts |
| `do-phone`, `do-screen`, `do-screen--bramble`, `do-screen--dusk`, `do-lock`, `do-call`, `do-calllog` | Phone screens, lock screens, call interfaces, and call history |
| `do-post`, `do-story`, `do-comments`, `do-comment`, `do-handle` | Social posts, story layouts, comments, and account handles |
| `do-browser`, `do-results`, `do-map`, `do-event` | Browser/search results, map cards, and calendar or event details |
| `do-doc`, `do-report`, `do-case`, `do-dossier`, `do-contract`, `do-archive` | Document, report, case-file, contract, and archive-style layouts |
| `do-card`, `do-receipt`, `do-invoice`, `do-ticket`, `do-pass` | Cards, receipts, invoices, tickets, and boarding-pass-style elements |
| `do-transcript`, `do-voice`, `do-notif`, `do-alert` | Transcripts, voice-note content, notifications, and system alerts |
| `do-center`, `do-justify`, `do-narrow`, `do-wide`, `do-float-right` | Alignment and layout utilities |

Use only the elements you need. The classes are optional; ordinary paragraphs and standard AO3 work metadata remain styled without them. Some components use modifier classes together with a base class, such as `do-chat do-chat--wa` or `do-letter do-letter--aged`.

## Notes and limitations

- Keep the CSS and HTML preview files together in the same folder for easy project organization. The preview includes its stylesheet directly, so it does not require a separate CSS file to render.
- The HTML preview contains fictional sample copy to demonstrate the layouts. Replace it with your own test text when checking a particular work.
- The stylesheet is intended for AO3 Work Skin use. It is not a general-purpose website theme.
- If you modify the CSS, test it on AO3 at both desktop and mobile widths. A browser preview cannot perfectly reproduce AO3's own page structure or every skin interaction.
- The supplied CSS is the stylesheet to paste into AO3. The HTML file is a separate preview document and does not need to be pasted into AO3.
- The preview may use externally hosted fonts. If those fonts cannot load, the page will fall back to locally available fonts.

---

**Theme name:** Bramble & Ink  
**Palette:** Blueberry · Plum · Mulberry · Lilac · Soft Pink  
**Included files:** CSS stylesheet, standalone HTML preview, and this README
