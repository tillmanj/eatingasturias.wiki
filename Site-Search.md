While [Minimal Mistakes](https://github.com/mmistakes) comes with [support](https://mmistakes.github.io/minimal-mistakes/docs/configuration/#site-search) for Lunr, Algolia, and Google Site Search, I found all of them insufficient for my purposes:
- Lunr is no longer maintained, and requires wild amounts of configuration
- Algolia is 100% AI Slop now
- Google is, well, Google Slop

So, I have added support to Minimal Mistakes for using [Pagefind](https://pagefind.app/). It is a fully static search library designed with SSGs like Jekyll in mind. Specifically, it is:
- lightweight
- fast
- pretty
- not a total headache to get up and running
- easy to tweak the index through html attributes
- not a database
- functional without third party services
- dependency-free

# Integration
> [!CAUTION]
> This process only works with Pagefind 1.5.0+ which is currently in (Fast-moving) beta

The process for integrating Pagefind into Minimal Mistakes is as follows:
## Initial installation
1. Download the appropriate release package for your host architecture from the Pagefind [releases page](https://github.com/Pagefind/pagefind/releases).
2. create a `_bin` directory in your Jekyll site
3. inside that directory, install the executable (or execute npx pagefind@beta)
4. create a `pagefind.rb` plugin on your site to trigger the system after site build.
```ruby
# a Jekyll plugin to automatically run Pagefind search indexer after compile
# adapted from https://www.bfoliver.com/2025/pagefind

module Jekyll
  class PostCompileCommand < Jekyll::Generator
    safe true
    priority :lowest

    def generate(site)
      Jekyll::Hooks.register :site, :post_write do |_site|
        command = './_bin/pagefind@beta --site _site'
        puts "Running: #{command}"
        system(command)
      end
    end
  end
end
```
## Minimal Mistakes Changes
The following changes need to be made to MM files to integrate Pagefind into the existing layout:
### Search Scripts File
Create a file named `pagefind-search-scripts.html` in `/_includes/search/` with the contents:
```html
<link href="/pagefind/pagefind-component-ui.css" rel="stylesheet">
<script src="/pagefind/pagefind-component-ui.js" type="module"></script>
```
and then edit `/_includes/scripts.html` to add an additional when statement to the `case search_provider` statement:
```html
{% if site.footer_scripts %}
  {% for script in site.footer_scripts %}
    <script src="{{ script | relative_url }}"></script>
  {% endfor %}
{% else %}
  <script src="{{ '/assets/js/main.min.js' | relative_url }}"></script>
{% endif %}

{% if site.search == true or page.layout == "search" %}
  {%- assign search_provider = site.search_provider | default: "lunr" -%}
  {%- case search_provider -%}
    {%- when "lunr" -%}
      {% include_cached search/lunr-search-scripts.html %}
    {%- when "google" -%}
      {% include_cached search/google-search-scripts.html %}
    {%- when "algolia" -%}
      {% include_cached search/algolia-search-scripts.html %}
    {%- when "pagefind" -%}
      {% include_cached search/pagefind-search-scripts.html %}
  {%- endcase -%}
{% endif %}

{% include analytics.html %}
{% include /comments-providers/scripts.html %}

{% if site.after_footer_scripts %}
  {% for script in site.after_footer_scripts %}
    <script src="{{ script | relative_url }}"></script>
  {% endfor %}
{% endif %}
```
### Search Form
And finally we edit the search form that handles the modal search interface. To do so, we edit `/_includes/search/search_form.html` to include a when statement for pagefind:
```html
<div id="search" class="search-content__inner-wrap">
  {%- assign search_provider = site.search_provider | default: "lunr" -%}
  {%- case search_provider -%}
    {%- when "lunr" -%}
      <form class="search-content__form" onkeydown="return event.key != 'Enter';" role="search">
        <label class="sr-only" for="search">
          {{ site.data.ui-text[site.locale].search_label_text | default: 'Enter your search term...' }}
        </label>
        <input type="search" id="search" class="search-input" tabindex="-1" placeholder="{{ site.data.ui-text[site.locale].search_placeholder_text | default: 'Enter your search term...' }}" />
      </form>
      <div id="results" class="results"></div>
    {%- when "google" -%}
      <form onsubmit="return googleCustomSearchExecute();" id="cse-search-box-form-id" role="search">
        <label class="sr-only" for="cse-search-input-box-id">
          {{ site.data.ui-text[site.locale].search_label_text | default: 'Enter your search term...' }}
        </label>
        <input type="search" id="cse-search-input-box-id" class="search-input" tabindex="-1" placeholder="{{ site.data.ui-text[site.locale].search_placeholder_text | default: 'Enter your search term...' }}" />
      </form>
      <div id="results" class="results">
        <gcse:searchresults-only></gcse:searchresults-only>
      </div>
    {%- when "algolia" -%}
      <div class="search-searchbar"></div>
      <div class="search-hits"></div>
    {%- when "pagefind" -%}
      <pagefind-input autofocus="true"></pagefind-input>
      <pagefind-summary></pagefind-summary>
      <pagefind-results show-images="true" hide-sub-results="true"></pagefind-results>
  {%- endcase -%}
</div>
```
## Sources
This feature was made with information from:
- [Ben Oliver](https://www.bfoliver.com/2025/pagefind)
- The new [Pagefind UI documentation](https://ui.pagefind.app/)