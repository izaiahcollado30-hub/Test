<div align="center">

```
      .-""-.
     /  ..  \        ______________
    |   \/   |      |  _________   |
     \  __  /       | | ~ ~ ~ ~ | |
      '.__.'        | |_________| |
       |  |         |  _________  |
    ___|  |___      | |_________| |
                    |  _________  |
                    | |_________|o|
                    |_____________|
                       WISP LOCKER
```

# Wisp Locker 2

**A tiny hand-drawn digital locker for your videos, pictures, notes, files and songs.**
Pencil-sketch art in the spirit of OMORI's white space. One HTML file. No server. No sign-up.

![single file](https://img.shields.io/badge/single-HTML%20file-a9d5f5?style=for-the-badge&labelColor=15151b)
![no dependencies](https://img.shields.io/badge/dependencies-none-f9bcd3?style=for-the-badge&labelColor=15151b)
![local first](https://img.shields.io/badge/data-stays%20on%20your%20device-fce9a2?style=for-the-badge&labelColor=15151b)

<img src="docs/home.png" alt="Home page: a hand-drawn locker with shelves for videos, pics, notes, files and songs" width="760">

</div>

---

## What is this?

Wisp Locker is a personal stash that looks like a school locker you drew in the margins of your notebook. Open the door, drop things inside, and scroll through them later on your own **For You Page**.

Everything is stored in your browser with IndexedDB. Nothing is uploaded anywhere.

## Pages

| Page | What it does |
| --- | --- |
| **Home** | A big drawn locker. Tap the handle and the door swings open to show your shelves and how much is on each. A little wisp keeps you company in a dialogue box. |
| **Dashboard** | The inside of the locker: your ID card (picture, name, bio, locker number), a drop zone, a note pad, and every item sorted into shelves. |
| **FYP** | A full-height, snap-scrolling feed of everything in your locker, shuffled. Videos autoplay, songs spin on a record, notes show as paper. |

<table>
  <tr>
    <td><img src="docs/dashboard.png" alt="Dashboard with ID card, drop zone and item cards"></td>
    <td><img src="docs/fyp.png" alt="FYP feed showing a note"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dashboard</sub></td>
    <td align="center"><sub>FYP</sub></td>
  </tr>
</table>

## Features

- **Upload anything:** videos, pictures, songs and any other file. Drag and drop, or pick them from your device. Files are sorted onto the right shelf automatically.
- **Write notes:** a built-in note pad. Notes get their own shelf and show up in the feed.
- **Profile ID card:** profile picture, name, a short bio and your own locker number. The number appears on the locker door.
- **Music player:** a mini player that stays open while you move between pages. Previous, next, seek, and auto-advance to the next song.
- **FYP feed:** snap scrolling, autoplaying muted videos with a sound toggle, like button, shuffle, and up/down buttons.
- **Likes:** heart anything. Likes are remembered.
- **Viewer:** open pictures, videos, notes and text files full size. Text-like files show a preview.
- **Take out:** save any item back out of the locker to your computer.
- **Light and dark:** white space by day, black space by night. It follows your system theme.
- **Phone friendly:** the layout works down to small phone widths.
- **Accessible bits:** keyboard focus rings, labelled buttons, `Esc` closes the viewer, arrow keys scroll the FYP, and animations switch off if you prefer reduced motion.

## Run it

There is nothing to install or build.

1. Download `wisp-locker-v2.html`.
2. Double-click it to open it in your browser.

That is it. The pixel and handwriting fonts load from Google Fonts, so you need internet the first time. Offline, the page falls back to system fonts and works the same.

### Put it on GitHub Pages

1. Rename `wisp-locker-v2.html` to `index.html`.
2. Push it to a repository.
3. In **Settings > Pages**, choose your branch and the root folder.

Your locker will be live at `https://<you>.github.io/<repo>/`. Each visitor gets their own private locker in their own browser.

## Where your stuff lives

Items are saved in your browser's IndexedDB (database name `wisp-locker`, with an `items` store and a `meta` store for your profile and likes).

- Your locker belongs to **one browser on one device, at one address**. Opening the file from a different folder, or visiting a different URL, shows a different, empty locker.
- Clearing site data for the page empties the locker.
- There is no sync and no backup. Use **Take out** on anything you cannot lose.
- If the browser blocks storage (some private windows), a notice appears and items last only until you close the page.

## Make it yours

All colors, fonts and line weight are tokens at the top of the `<style>` block:

```css
:root{
  --paper:#ffffff;   /* the white void */
  --ink:#15151b;     /* pencil */
  --blue:#a9d5f5;
  --pink:#f9bcd3;
  --yellow:#fce9a2;
  --red:#cc2238;     /* hearts and delete */
  --font-ui:"DotGothic16", ...;
  --font-hand:"Gaegu", ...;
  --line:3px;
}
```

A matching dark set lives in the `prefers-color-scheme: dark` block right below it. Change a token and the whole site follows.

## How the sketch look works

Every outline is a plain CSS border on a pseudo-element, run through an SVG `feTurbulence` + `feDisplacementMap` filter so the line wobbles like pencil. The text sits above the wobbly layer, so it stays sharp. Three filter seeds are swapped on a loop to make the locker door and a few other pieces "boil" like hand-drawn animation.

## Built with

- Plain HTML, CSS and JavaScript. No framework, no bundler, no package manager.
- IndexedDB for storage.
- `IntersectionObserver` for FYP autoplay.
- SVG icon sprite drawn by hand for this project.
- Fonts: [DotGothic16](https://fonts.google.com/specimen/DotGothic16) and [Gaegu](https://fonts.google.com/specimen/Gaegu) from Google Fonts.

## Good to know

- Videos play only in formats your browser supports (MP4 and WebM are safe; MKV usually is not).
- Very large uploads depend on how much space your browser allows for the site.
- Sound in the FYP starts muted. Tap the sound button to turn it on.

## Ideas for later

- [ ] Export and import the whole locker as one backup file
- [ ] Folders or tags inside the locker
- [ ] Search
- [ ] Locker stickers and decorations you can place on the door
- [ ] Playlists

## Credits

Visual mood inspired by OMORI's hand-drawn white space. The wisp is an original character made for this project. This is a fan-style tribute and is not affiliated with OMOCAT or any game.

## License

MIT. Do what you like, and keep a copy of the notice.

<div align="center">
<sub>made with a pencil and a little flame</sub>
</div>
