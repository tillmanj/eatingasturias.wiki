Welcome to the Eating Asturias wiki!

This is the documentation section for the Eating Asturias [Jekyll](https://jekyllrb.com/) theme and associated plugins. It is designed to be a complete package for creating a text-dense informational website that can be adapted quickly to any number of other projects.
# About Eating Asturias
[Eating Asturias](https://eatingasturias.com/) is _The English-Language Encyclopedia of Asturian Gastronomy_, a website dedicated to bringing the best of Asturian food culture to the English-speaking world. Equal parts [cookbook](https://eatingasturias.com/wiki/Recipe_Index), [travel guide](https://eatingasturias.com/wiki/Visit_Asturias), and [ethnography](https://eatingasturias.com/wiki/Food_Culture).

It has gone through several iterations as I have attempted to find a good way to architect all of the information on the site. 

Beginning life as a WordPress blog, it became obvious within a year or so that it could not continue on in that fashion. While WordPress was good at helping with SEO and enforcing writing standards, the credibility problems of the plugin ecosystem and limited functionality for data-driven websites eventually meant that the amount of time I spent maintaining ugly hacks and kludges just to do basic things like summarizing data was more than I spent actually writing.

I then developed a second iteration of the website using MediaWiki. Primarily I did this in order to have better control over the plugin ecosystem, more powerful inclusion and summarizing tools, and a familiar layout and design language for users.

This worked well for a year or so, and then I began to run into some problems with MediaWiki. Plugins I relied on were not keeping pace with security releases of MediaWiki, the database model was very heavy on my hosting resources and achieving reasonable PageSpeed scores was becoming a full-time job.

In the meantime, I had begun playing around with static site generators for my personal website and had come to really enjoy using [Jekyll](https://jekyllrb.com/) to manage it. the added benefit of being able to store the whole website as a Markdown "vault" and manage it via Obsidian made my writing process insanely more productive.

I began investigating whether or not it would be possible to (once again) migrate Eating Asturias into this type of set up. This repository is the result of those investigations.