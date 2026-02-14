# UX & Interface Basics
Eating Asturias uses a custom built Jekyll theme based on [Minimal Mistakes](https://mmistakes.github.io).

The following additional resources are used to assemble the site:
- [ET_Bembo](https://github.com/DavidBarts/ET_Bembo) font stack from David Barts.

# Layout Standards
Notes on the policy for document layout (in both Markdown and HTML) for Eating Asturias

## Headlines
We use only three headlines on Eating Asturias: `<h1>, <h2> and <h3>.`
There is only one `<h1>` tag per document, and it is the title of the document.

## Landmarks
All documents on the site are properly structured using HTML landmarks
[prmgxs9d.bmp](https://github.com/user-attachments/files/25314684/prmgxs9d.bmp)

```html
<html>
<head></head>
<body>
	<header></header>
	<nav></nav>
	<main></main>
	<aside></aside>
	<footer></footer>
</body>
</html>
```
We do not ever use div tags for landmarks.

# Typography
Some notes on the typographical settings for Eating Asturias.
## Text Alignment
We use ragged alignment, never justified text.
## HTML is for Layout, CSS is for Display
`text-transform` is your friend
## Symbols
- We use curly (“smart”) quotes
- both the en-dash and em-dash are employed according to [accepted rules](https://www.merriam-webster.com/grammar/em-dash-en-dash-how-to-use)
## Fonts Used
The main (serif) font family is [[Edward Tufte]]’s [ET Book webfont](https://edwardtufte.github.io/et-book/)
The Heading (sans serif) font is Gill Sans MT

> [!NOTE] Gill Sans
> Note that Gill Sans is the top of the stack and corresponds to what is used in Tufte's books
> However, it is not a free font, so if it is not present on the computer that is viewing the webpage
> The free Google 'Lato' font is used instead. It is similar.
> 


The settings in variables.scss are:
```sass
/* system typefaces */
$serif: ETBook, "Chronicle Text G2", Palatino, "Palatino Linotype", "Palatino LT STD", "Book Antiqua", Georgia, serif !default;
$sans-serif: -apple-system, BlinkMacSystemFont, "Gill Sans", "Gill Sans MT", "Gotham Narrow", "Lato", Calibri, sans-serif !default;
$monospace: Consolas, "Liberation Mono", Menlo, Courier, monospace !default;
```

The includes fonts.scss file sets out individual font faces:
```sass
@font-face {
  font-family: 'ETbook';
  src: url("../fonts/et-book-roman-line-figures/et-book-roman-line-figures.eot");
  src: url("../fonts/et-book-roman-line-figures/et-book-roman-line-figures.eot?#iefix") format("embedded-opentype"), url("../fonts/et-book-roman-line-figures/et-book-roman-line-figures.woff") format("woff"), url("../fonts/et-book-roman-line-figures/et-book-roman-line-figures.ttf") format("truetype"), url("../fonts/et-book-roman-line-figures/et-book-roman-line-figures.svg#etbemboromanosf") format("svg");
  font-weight: normal;
  font-style: normal;
  font-display: swap
}

@font-face {
  font-family: 'ETbook';
  src: url("../fonts/et-book-display-italic-old-style-figures/et-book-display-italic-old-style-figures.eot");
  src: url("../fonts/et-book-display-italic-old-style-figures/et-book-display-italic-old-style-figures.eot?#iefix") format("embedded-opentype"), url("../fonts/et-book-display-italic-old-style-figures/et-book-display-italic-old-style-figures.woff") format("woff"), url("../fonts/et-book-display-italic-old-style-figures/et-book-display-italic-old-style-figures.ttf") format("truetype"), url("../fonts/et-book-display-italic-old-style-figures/et-book-display-italic-old-style-figures.svg#etbemboromanosf") format("svg");
  font-weight: normal;
  font-style: italic;
  font-display: swap
}

@font-face {
  font-family: 'ETbook';
  src: url("../fonts/et-book-bold-line-figures/et-book-bold-line-figures.eot");
  src: url("../fonts/et-book-bold-line-figures/et-book-bold-line-figures.eot?#iefix") format("embedded-opentype"), url("../fonts/et-book-bold-line-figures/et-book-bold-line-figures.woff") format("woff"), url("../fonts/et-book-bold-line-figures/et-book-bold-line-figures.ttf") format("truetype"), url("../fonts/et-book-bold-line-figures/et-book-bold-line-figures.svg#etbemboromanosf") format("svg");
  font-weight: bold;
  font-style: normal;
  font-display: swap
}

@font-face {
  font-family: 'ETbook';
  src: url("../fonts/et-book-roman-old-style-figures/et-book-roman-old-style-figures.eot");
  src: url("../fonts/et-book-roman-old-style-figures/et-book-roman-old-style-figures.eot?#iefix") format("embedded-opentype"), url("../fonts/et-book-roman-old-style-figures/et-book-roman-old-style-figures.woff") format("woff"), url("../fonts/et-book-roman-old-style-figures/et-book-roman-old-style-figures.ttf") format("truetype"), url("../fonts/et-book-roman-old-style-figures/et-book-roman-old-style-figures.svg#etbemboromanosf") format("svg");
  font-weight: normal;
  font-style: normal;
  font-display: swap
}
```

## Quotations
- Regular `>` preceded markdown quotes are rendered as Pull Quotes, right-aligned. 
- Full-width quotes (blockquotes) are rendered via the `{:.blockquote}` pseudo-tag on a line after the quote

# Image Standards
https://jampack.divriots.com/
## Image Formats
We follow [mdn web docs](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types) recommendations:
- For photographs, we use AVIF with PNG fallback via Picture elements
- For animations, AVIF with GIF fallback
- For user interface elements, icons, diagrams, etc. we use SVG
## Image Dimensions
- **header.overlay image** dimensions: 1600x600
- Splash Images are at 3:2

> [!WARNING]  
> Minimal Mistakes [Hero Overlay ](https://mmistakes.github.io/minimal-mistakes/layout/uncategorized/layout-header-overlay-image/) cannot handle `'` in paths. This is a Liquid escape issue. Might be worth forking and fixing

## Galleries
Handled by the MM [Gallery Helper](https://mmistakes.github.io/minimal-mistakes/post%20formats/post-gallery/)

## HTML < Picture > Element
We are using the picture element to serve progressively crappier images to older and older browsers.
```html
<figure>
	 <picture>
		 <source srcset="photo.avif" type="image/avif" />
		  <source srcset="photo.webp" type="image/webp" />
		  <img src="photo.jpg" alt="photo" />
	</picture>
  <figcaption>Photo Caption</figcaption>
</figure>
```
