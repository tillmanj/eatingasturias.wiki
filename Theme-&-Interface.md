# UX & Interface Basics
Eating Asturias uses a custom built Jekyll theme based on [Minimal Mistakes](https://mmistakes.github.io).

The following additional resources are used to assemble the site:
- [ET_Bembo](https://github.com/DavidBarts/ET_Bembo) font stack from David Barts.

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