# Sifted Ideas

A notebook of translations, reading notes and essays, published with [Quartz](https://quartz.jzhao.xyz).

## What's in this folder

```
content/                 everything you write
  index.md               the front page (epigraph and sections)
  about.md
  essays/                finished pieces
  notes/                 reading notes
  translations/analogia/ the Melandri serial
  sources/               the texts Melandri and you draw on
  images/                pictures used on pages
  templates/             starting points for new pages (not published)
quartz.config.yaml       site settings: name, fonts, colours
quartz/styles/custom.scss  the house style (epigraph, plates, facing-page translation)
.github/workflows/deploy.yml  publishes the site whenever you push
```

## Put it online (once, about 20 minutes)

1. Make a free account at github.com if you don't have one, and install **GitHub Desktop** (desktop.github.com).
2. In GitHub Desktop: **File > Add local repository**, choose this folder, and when it says it isn't a repository, click **create a repository**. Name it `sifted-ideas`. Then click **Publish repository** (untick "Keep this code private" if your GitHub plan doesn't include private Pages).
3. On github.com, open the repository, go to **Settings > Pages**, and under **Source** choose **GitHub Actions**.
4. Go to the **Actions** tab. A run called "Publish Sifted Ideas" builds the site in a minute or two. If it hasn't started, open it and click **Run workflow**.
5. Your site is live at `https://YOUR-USERNAME.github.io/sifted-ideas`.

## Write in Obsidian

1. Install Obsidian (obsidian.md) and choose **Open folder as vault**, picking the `content` folder.
2. In **Settings > Core plugins**, turn on **Templates**, and set its folder to `templates`. New pages can then start from the instalment, source, note or essay template.
3. Link pages with `[[double brackets]]`. Every link shows up as a backlink on the other page and in the graph.
4. Put each page in the right folder: essays in `essays`, notes in `notes`, and so on. The folder decides the section.
5. When you're ready to publish, open GitHub Desktop, write a short summary, click **Commit**, then **Push**. The site updates in a couple of minutes.

## Facing-page translation

In an instalment, each paragraph pair looks like this:

```html
<div class="parallel">
<p class="it">Testo italiano.</p>
<p class="en">English text.</p>
</div>
```

On wide screens the Italian sits beside the English; on phones it comes first. The "English only" box at the top of the page hides the Italian.

## Your own domain (later)

Buy a domain (for example siftedideas.com). In the repository's **Settings > Pages**, enter it under **Custom domain** and follow GitHub's DNS instructions. Then, in `.github/workflows/deploy.yml`, replace the `base-url:` line with your domain, for example `base-url: siftedideas.com`.

## Rights

The Cratylus epigraph (Jowett) and the 1824 Archimedes engraving are in the public domain. Melandri's text is in copyright: excerpts with commentary are fine, but ask the publisher before serialising the whole book.
