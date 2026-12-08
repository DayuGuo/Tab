# Tab

A Bear Blog theme with outlined navigation tabs, a narrow reading column, and light and dark palettes. It pairs Noto Sans SC with system font fallbacks for Chinese and English text.

![Tab on a desktop in light mode](preview-light.png)

[Dark mobile preview](preview-dark.png) · [See the theme on a live blog](https://anotherdayu.com/)

## Install

1. In the Bear dashboard, open **Themes → Edit theme CSS**.
2. Paste all of [`theme.css`](theme.css) into the CSS editor and save. Keep the font `@import` near the top.
3. In **Nav**, use relative links for your tabs. For example, `[Home](/) [Blog](/blog/)`.

Tab highlights Home on the homepage and Blog on articles and the blog index. A page at `/moments/` can use the class `moments-page`, and a page at `/link-exchange/` can use `links-page`. Add the class in that page's attributes as `class_name: moments-page` or `class_name: links-page`. You can adapt the active-tab selectors in the stylesheet for other paths. [Bear's styling guide](https://docs.bearblog.dev/styling/) · [Navigation guide](https://docs.bearblog.dev/navigation/)

## Optional one-tap Like

Tab styles Bear's native **Like** button. To queue a tap during Bear's initial three-second wait, append [`upvote-queue.html`](upvote-queue.html) to **Settings → Header and footer directives → Footer directive**. This requires an upgraded Bear Blog account. While waiting, the button keeps its **Like** label and changes color. Bear handles submission. [Bear Blog plans](https://docs.bearblog.dev/pricing/)

## Font

The stylesheet loads [Noto Sans SC](https://fontsource.org/fonts/noto-sans-sc) through Fontsource on jsDelivr. The font is licensed under the SIL Open Font License 1.1.

## License

Tab's CSS and optional script are available under the [MIT License](LICENSE).
