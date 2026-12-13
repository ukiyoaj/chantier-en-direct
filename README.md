# Chantier en direct

Colored cursors build your web page in front of you, like a team working together on a design file. Each cursor selects an element, types its text letter by letter or reveals it, then moves on while the page scrolls by itself.

[Live demo](https://ukiyoaj.github.io/chantier-en-direct/) (the demo page builds itself)

![Cursors building the page](demo.gif)

[Full video, 35 s](demo.mp4)

## Add it to your site

Copy `css/chantier.css` and `js/chantier.js` into your project, then load them in the `<head>`. The script has to be in the head and without `defer`, so it can hide the blocks before the page shows up.

```html
<link rel="stylesheet" href="css/chantier.css">
<script src="js/chantier.js" data-logo="aj"></script>
```

Then mark the elements you want built:

```html
<section data-frame data-l="hero">
  <h1 class="b t" data-l="title">My name</h1>
  <p class="b t">Some text.</p>
  <img class="b" src="photo.jpg" alt="">
</section>
```

| Marker | Effect |
|---|---|
| `class="b"` | block revealed by a cursor |
| `class="b t"` | text typed letter by letter (plain text only, no tags inside) |
| `data-frame` | area framed before it gets filled |
| `data-l="name"` | label shown on the selection box |

A block can contain other blocks: they are built after it.

## Options

| Attribute on the `<script>` tag | Default | Effect |
|---|---|---|
| `data-logo` | first 2 letters of the page title | text of the logo shown at the start |
| `data-agents` | 16 (10 on mobile) | number of cursors |
| `data-noms` | Nova, Pixel, Byte… | cursor names, separated by commas |
| `data-auto` | `true` | `false` to start it yourself with `Chantier.lancer()` |
| `data-lang` | the page's `lang` | language of the control bar, `en` or `fr` |

`Chantier.toutConstruire()` shows everything at once. The colors can be changed with the CSS variables `--chantier-hud`, `--chantier-texte`, `--chantier-encre` and `--chantier-duree`, and the cursor colors in the `COULEURS` array of `js/chantier.js`.

If the visitor has "reduce motion" turned on, the page shows up finished with a button to play the animation. If the script fails to load, the page just displays normally.

## How it works

The script lists every `.b` and `[data-frame]` element in page order. Each cursor takes the next free one, preferably on screen, and waits if its parent isn't built yet. Text is split in two spans, the typed part and a transparent rest, so the layout never moves. Blocks are revealed with a CSS `clip-path` animation. One `requestAnimationFrame` loop moves the cursors, draws their trails on a canvas and scrolls the page.

## License

[MIT](LICENSE), Amine Jebali ([ukiyoaj.github.io](https://ukiyoaj.github.io))
