# AO3 Work Skins

These are my personal Archive of Our Own (AO3) Work Skins, the ones I use for my own fics. Each design comes with a CSS stylesheet, a standalone HTML preview, a preview image, and an installation guide. You are welcome to download them and use them for your own stories.

Created and maintained by **Joysan14**.

## Browse the collection

Visit the catalogue website:

**https://joysan14.github.io/ao3-work-skins/**

and 

**https://ao3-work-skins.netlify.app/**

You can also browse the source files directly in this repository.

## What's included

- **Work Skin collection:** individual colour and layout themes, each with its own CSS stylesheet, HTML preview, preview image, and installation guide.
- **Story-specific Work Skins:** dedicated layouts made for particular fics.

### Themes

ABOverse · Blood Skin · **Bramble & Ink** · Celestial Golden · Cocoa · Cotton Candy Chaos · Cranberries Kiss · Deep Ocean · Dusted Lilac · Fig Velvet · Grand Line · Industrial Grunge · Midnight Blue · Military Classified Files · Noir Cinema · Vanilla Rose Sage · Westerosi

### Story-specific

A House of Good Men · Being Alive

## Repository layout

Each theme lives in its own folder, named after the theme:

```
index.html                  the catalogue website
README.md                   this file
Theme_Brumble_Berry/        one folder per theme (Bramble & Ink shown here)
  Theme_Brumble_Berry.css
  Theme_Brumble_Berry.html
  Theme_Brumble_Berry_Preview.png
  README.md                 the theme's installation guide
```

## Using a theme on AO3

These are **Work Skins**: they style individual works, and you attach one to each story you want it on.

1. Open the theme's `.css` file and copy the complete stylesheet.
2. On AO3, go to **My Dashboard → Skins → My Work Skins** and select **Create Work Skin**.
3. Give the skin a title and paste the CSS into the **CSS** field, then submit.
4. Edit your work (or start a **New Work**), scroll to **Associations**, and pick your skin under **Select Work Skin**.
5. Use AO3's HTML editor to add the theme's custom classes where you want them, then save or post.

The `.html` files are standalone browser previews. They show the theme and its custom formatting examples, and they are not uploaded to AO3. Check each theme's installation guide for custom formatting classes and any limitations.

## A note on downloads

A skin only styles a story on AO3 itself. According to AO3's own guidance, CSS formatting does not carry over into downloaded EPUB, MOBI, PDF or HTML files, so a downloaded copy of a story will appear without the skin.

## Adding a new theme

1. Create a folder named `Theme_<Name>` containing `<folder>.css`, `<folder>.html`, a preview image, and a `README.md`.
2. Add one line to the `THEMES` list in `index.html`, for example `{name:'Bramble & Ink',folder:'Theme_Brumble_Berry',files:{img:'Theme_Brumble_Berry_Preview.png'}}`. The `files` override is only needed when a file name differs from the default (`<folder>.css`, `<folder>.html`, `<folder> Preview.png`, `README.md`).

## Credits and disclaimer

This is an independent, fan-created collection. It is not affiliated with, endorsed by, or officially associated with Archive of Our Own or the Organization for Transformative Works. Respect any third-party rights and attributions noted in individual theme documentation.
