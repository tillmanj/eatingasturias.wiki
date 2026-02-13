This is a collection of hints and reminders for dealing with small annoyances that crop up when using [Liquid](https://shopify.github.io/liquid/) scripting for site development.

# Comments
Unlike HTML or Markdown comments, which are inserted into the source files by Jekyll, Liquid `{% comment %}` ... `{% endcomment %}` are un-rendered. Any text within the opening and closing comment blocks will not be printed, and any Liquid code within will not be executed.

This should be combined with the `{% raw %}`... `{% endraw %}` liquid tag to disable tag processing (for things like handlebars) that might otherwise be processed even inside a comment block:

```Liquid
{% comment %}{% raw %}
In Handlebars, {{ this }} will be HTML-escaped, but {{{ that }}} will not.
{% endraw %}{% endcomment %}
```

*Please note that Jekyll 4.X does not use Liquid 5, and thus Inline Comments are not available.*

*[source](https://stackoverflow.com/questions/27007323/how-do-you-comment-out-in-liquid)* | *[docs](https://shopify.github.io/liquid/tags/template/)*