# Psychedelic — AO3 Work Skin

A vivid, high-contrast Archive of Our Own (AO3) Work Skin built around deep violet, electric purple, hot pink, acid lime and bright cyan. The design pairs a dark, atmospheric outer frame with pale lavender reading panels, then carries its neon palette through story formatting, fictional documents and digital-interface components. The accompanying HTML file is a standalone browser preview of the skin and its examples.

## Files

- `Theme Psychedelic AO3-Compatible.css` — stylesheet intended for AO3's Work Skin system. It is the AO3-ready version with the unsupported decorative overlay removed.
- `Theme Psychedelic AO3-Compatible.html` — standalone HTML preview. It includes the stylesheet and sample content so the theme and its components can be inspected in a browser.
- `README.md` — project notes, palette reference and installation guidance.

## Design direction

Psychedelic uses a near-black purple foundation and vivid neon accents to create a playful, surreal, high-energy visual identity. The outer work frame uses layered gradients and inset borders to create depth. Pale lavender and near-white panels provide a calmer reading surface, while violet, magenta, cyan and lime distinguish links, labels, highlights and interface details.

The theme aims to balance its deliberately saturated visual language with readable story text. The neon palette is strongest in framing and accents; the main prose sits on a light panel with dark text.

### Core colour palette

| Role | Colour | Hex |
|---|---|---|
| Main outer background | Deep cosmic purple | `#1A0B3B` |
| Deep shadow | Near-black violet | `#0B0220` |
| Primary accent | Electric violet | `#4B10C9` |
| Secondary accent | Bright violet | `#6715FF` |
| Hot pink | Neon pink | `#FE14BB` |
| Magenta | Deep magenta | `#A800BF` |
| Secondary magenta | Vivid magenta | `#B5008A` |
| Electric cyan | Bright turquoise | `#10FEE2` |
| Acid lime | Neon green | `#8AFF00` |
| Main reading panel | Pale lavender | `#E6DCFF` |
| Light panel | Soft lavender-white | `#F4EEFF` |
| Panel border | Muted lavender | `#B9A3F0` |
| Bright text / highlights | Near-white | `#FBF8FF` |
| Pale lime accent | Soft acid green | `#E6FFB0` |

The stylesheet also uses related violet, pink, cyan and green shades, plus translucent versions of the palette for borders, shadows and layered backgrounds.

## Typography and reading layout

The theme uses **Atkinson Hyperlegible** as its preferred typeface, with system sans-serif fallbacks including Segoe UI, Verdana and Tahoma. This gives the interface a clean, contemporary appearance and supports legibility across story text and compact interface labels.

The CSS styles AO3's work content areas, including the preface, chapter content and afterword. It also includes paragraph spacing, book-style paragraph helpers, justified text, link and focus styling, and responsive sizing for embedded content. The main reading panels use dark text against pale lavender backgrounds.

## Component catalogue

The HTML preview is a component sampler and reference library. It demonstrates reusable story treatments and fictional inserts, including the following groups.

### Story and narrative formatting

- Work title, subtitle, byline, epigraph and metadata
- Chapter headings, chapter numbers, subtitles and ornaments
- Open paragraphs, book-style paragraphs and drop caps
- Dialogue, internal thoughts and point-of-view markers
- Flashbacks, memories, dreams and scene transitions
- Pull quotes, inline quotations and alignment treatments

### Notes and reader communication

- Opening and closing author notes
- Content warnings and chapter-specific notes
- Compact notes, spoiler advisories and update/schedule notices
- End notes and reading-oriented information panels

### Paper and correspondence

- Handwritten, aged and plain letters
- Postcards, sticky notes and short personal notes
- Formal correspondence and signatures

### Messaging, email and phone interfaces

- New-contact messages, SMS, iMessage and WhatsApp-style conversations
- Group chats and social direct messages
- Sender labels, typing indicators, replies and reactions
- Voice messages and attachments
- Email layouts and formal letters
- Lock screens, home screens and notification stacks
- Incoming calls, missed calls, call history and video calls

### Social media and web interfaces

- Social posts and comment threads
- Story trays and full-screen stories
- Mobile news headlines and browser search results
- Map cards, calendar events and system alerts
- Overheard speech, location markers and in-world news flashes
- Business and identity cards

### Documents and records

- Reports, incident records and case files
- Case folders, contracts and official documents
- Business cards and professional identity layouts
- Store receipts, invoices, event tickets and boarding passes
- Voice-note cards, transcripts and digital archive records
- Health-information pamphlets and safety leaflets

These components are presentation styles for use in a work. They do not create interactive applications, send messages, make calls, validate records or perform real-world actions. Any interface content shown in the preview is illustrative.

## Using the skin on AO3

1. Open AO3 and go to **Dashboard → Skins**.
2. Choose **Create Site Skin**.
3. Give the skin a name, such as **Psychedelic**.
4. Open `Theme Psychedelic AO3-Compatible.css` in a text editor.
5. Copy the complete CSS and paste it into the Site Skin CSS field.
6. Save the skin.
7. Select the saved skin as your active Site Skin.

The stylesheet is scoped to AO3's `#workskin` content area. AO3 controls the surrounding archive layout and restricts some CSS properties, so the result may differ from the standalone browser preview. This version removes the unsupported fixed-position pseudo-element overlay, `pointer-events` declaration and embedded SVG data-URL background that were flagged during the AO3 upload check. The layered gradient background and the rest of the theme styling are retained.

This addresses those reported upload errors, but AO3 may identify additional restrictions when the stylesheet is uploaded. If it does, review the newly reported property or selector and test the revised skin again.

## Using the HTML preview

Open `Theme Psychedelic AO3-Compatible.html` in a modern browser. No build tools or local server are required for the basic preview.

The HTML file is a demonstration page, not the file to upload as an AO3 Work Skin. It contains the stylesheet and sample story text, along with example component markup. Use the `.css` file for the actual Site Skin.

## Reusing components in a work

The HTML preview is the reference for component structures and class names. When adding a component to an AO3 work:

1. Find the component you want in the preview.
2. Copy its relevant HTML structure.
3. Replace the sample text and details with your own content.
4. Keep the class names and nested structure intact.
5. Paste the markup into an AO3 chapter or work field that accepts HTML.
6. Preview the work on AO3 and check both desktop and mobile layouts.

Changing or removing a class name may stop the corresponding styling from applying. Some components use a base class together with a modifier class. Preserve both, as well as the original nesting, when copying an example.

## Customisation

You can customise the theme by editing the colour values in `Theme Psychedelic AO3-Compatible.css`. For a consistent result:

- Adjust the deep-purple frame and its shadow layers together when changing the overall atmosphere.
- Keep the reading panels pale enough to maintain contrast with the dark text.
- Use violet for primary structure and links, and reserve hot pink, cyan and acid lime for selected accents.
- Check small labels, timestamps, warning panels and muted text separately. Neon colours can become difficult to read when used for long passages or at small sizes.
- Test long messages, narrow screens and large document components after changing spacing or sizing.
- Keep the HTML preview and stylesheet together so the examples remain a reliable reference for the theme.

AO3 supports a limited subset of CSS. Avoid relying on browser-only properties or features if AO3 rejects them or renders them inconsistently. The standalone HTML preview may display effects differently from AO3.

## Accessibility and readability

- Preserve clear contrast between text and its background, especially when using neon accents.
- Avoid using bright cyan, hot pink or acid lime for long blocks of small text.
- Do not use colour alone to communicate warnings, status or message direction.
- Keep meaningful text in the HTML rather than embedding it in images.
- Check the skin at mobile widths and browser zoom levels.
- Make sure timestamps, sender names and document metadata remain readable.

## Suggested project structure

```text
Psychedelic/
├── README.md
├── Theme Psychedelic AO3-Compatible.css
└── Theme Psychedelic AO3-Compatible.html
```

## Credits and usage

This is a custom AO3 Work Skin and standalone preview. Names, messages, organisations, dates and document contents in the preview are demonstration material. Replace them with content appropriate to your own work.

If you redistribute or adapt the files, keep the stylesheet and its matching HTML reference together and clearly identify any substantial modifications.
