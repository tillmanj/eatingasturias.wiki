Some notes on the structural design of Eating Asturias that might be of help to persons considering writing an article for the site, or building a similar type of site of their own.

# Silos
We begin by dividing all information on the site into three main silos based on user motivation. These silos were determined by multiple rounds of open card sorting sessions, followed by hybrid card sorting to confirm.
- **Recipes** :: If you want to learn about how people cook in Asturias and how to reproduce those dishes at home, this is where you should look.
- **Food Culture** :: If you want to know more about food in Asturias and what is grown, made, and eaten here, this section is for you.
- **Visit** :: If you are looking for information to plan a trip to Asturias, dive in here.

These three types of content represent distinct (and not often overlapping) motivations or _intentions_ in the site visitor. Those planning to visit Asturias and looking for restaurant recommendations might be somewhat interested in the surrounding food culture, but are less interested in how to cook those dishes at home. Those looking for new recipes to try are likewise somewhat interested in the surrounding culture the recipes come from, but are not as likely to be planning a vacation to the area. However (and this is why it occupies the center space in the menu) those who are primarily interested in the food culture of the region are equally likely to be interested in trying their hand at the recipes from that food culture as they are to be planning a visit to the region.

> [!NOTE]  
> These are defined in Jekyll as `site.data.navigation.main`


# Content Types
Within those silos, and occasionally across them as well, we have distinct types of content. For my purposes, a **Content Type** is anything that:
1. Has a defined *collection* in Jekyll
2. Has a defined *layout* in `_layouts` and optionally an *infobox* defined in `_includes`.

> [!NOTE]  
> These are what FrontMatter CMS calls Types and are defined in `frontmatter.json` under `frontMatter.taxonomy.contentTypes`

The reason that these things define a *content type* is that those two second order things (a page layout and an infobox) signal that the contents of that page require a specific display of information that is sufficiently different from other types, or from free-form articles. The first order (collection) requirement signals that there are sufficient number of those types of pages to need a reproducible, searchable, query-able _collection_ of those things, such as a corpus of recipes, which need:
1. a collection of recipes (sometimes called a cookbook) in order to meaningfully collect them together and set them off from other content, such as tips of cooking more generally
2. specialized layout of their data, such as a list of ingredients, steps for preparing the ingredients, and visual references to how the finished item should look
3. a dedicated *infobox* that contains tabular data about the recipe, such as nutritional information, allergen warnings, or yield data for the recipe

# Categories
Categories are used solely as _content-type_-specific organizational tools. Classification of recipes is done with categories, as are styles of beers or periods of (food) history. Many other types of categories are employed, as makes sense for each _collection_.

# Tags
Tags are _cross-content-type_ organizational tools, such as dates, locations (using the special *collections* of `comarcas`, `conceyos`, and `towns`, and basically anything else that can be added to Markdown as front matter. Tags are also used to group items according to sources (see Bibliography below), Proper Names mentioned in the article, and by terms of art or jargon.

# Bibliography
The bibliography is a complete list of all sources used in the preparation of the content on the site, each with (hopefully) links to each place within the site where it is cited. 

## Example Entry
```bib
@book{Alvarez2004CocinaTradicionalAsturiana,
  title = {Cocina {{Tradicional Asturiana}}: {{En Cuatro Estaciones}}},
  shorttitle = {Cocina {{Tradicional Asturiana}}},
  author = {{\'A}lvarez, Lluis Nel Estrada},
  year = 2004,
  publisher = {Picu Urriellu},
  googlebooks = {EArhPAAACAAJ},
  isbn = {978-84-933551-8-0},
  langid = {english},
  language = {en},
  keywords = {WANTED}
}
```

This is especially important in the recipes section, where the provenance of recipes is important to acknowledge, so as not to give the impression that I am claiming them as my own creations (except in the limited cases in which I am claiming to have developed the recipe myself).

# Glossary Entries
In addition to the above IA, there is the special case of the Glossary. The glossary is an interface to all of the Asturian-language content on the site, tied back to the above information schema via the correspondences:
- Domain :: Collection
- Subdomain :: Category
- Topic :: Tag

An example entry:
```yaml
- term: pa la fábrica
  connotation: negative
  definition: Too acidic; good only for making vinegar. 
  domain: sidra
  subdomain: flavors
  topic: acetic
```