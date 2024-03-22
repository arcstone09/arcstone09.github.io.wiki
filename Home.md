Welcome to the arcstone09.github.io wiki!
`{% comment %}"Pseudo-code" to illustrate the concept{% endcomment %}
{% assign all_categories = "" %}
{% for post in site.posts %}
  {% assign all_categories = all_categories | append: post.categories | join: "," %}
{% endfor %}
{% for study in site.study %}
  {% assign all_categories = all_categories | append: study.categories | join: "," %}
{% endfor %}
{% assign unique_categories = all_categories | split: "," | uniq %}

{% for category in unique_categories %}
  <h2 id="{{ category | slugify }}" class="archive__subtitle">{{ category }}</h2>
  
  {% comment %}Display posts from site.posts{% endcomment %}
  {% for post in site.posts %}
    {% if post.categories contains category %}
      {% include archive-single.html %}
    {% endif %}
  {% endfor %}
  
  {% comment %}Display posts from site.study{% endcomment %}
  {% for study in site.study %}
    {% if study.categories contains category %}
      {% include archive-single.html %}
    {% endif %}
  {% endfor %}
{% endfor %}
`
