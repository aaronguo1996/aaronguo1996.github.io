---
layout: default
permalink: /blog/
title: blog
nav: true
nav_order: 6
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post reading-list-blog">
  <header class="blog-heading">
    <h1>{{ site.blog_name | escape }}</h1>
    <p>{{ site.blog_description | escape }}</p>
  </header>

{% if paginator %}
{% assign postlist = paginator.posts %}
{% else %}
{% assign postlist = site.posts %}
{% endif %}

{% if site.show_drafts and postlist.size > 0 %}

<p class="blog-preview-note">Preview includes sample drafts.</p>
{% endif %}

  <div class="blog-reading-list">
    {% for post in postlist %}
      {% assign words = post.content | strip_html | number_of_words %}
      {% assign read_time = words | plus: 199 | divided_by: 200 | at_least: 1 %}
      <article class="blog-entry">
        <div class="blog-entry-meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%b %Y' }}</time>
          <span>{{ read_time }} min read</span>
        </div>
        <div class="blog-entry-main">
          {% if post.topic %}<p class="blog-topic">{{ post.topic | escape }}</p>{% endif %}
          <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
          {% if post.description %}<p class="blog-summary">{{ post.description | escape }}</p>{% endif %}
        </div>
      </article>
    {% else %}
      <p class="blog-empty">TBD</p>
    {% endfor %}
  </div>

{% if paginator.total_pages > 1 %}

<nav class="blog-pagination" aria-label="Blog pages">
{% if paginator.previous_page %}<a href="{{ paginator.previous_page_path | relative_url }}">Newer posts</a>{% endif %}
<span>Page {{ paginator.page }} of {{ paginator.total_pages }}</span>
{% if paginator.next_page %}<a href="{{ paginator.next_page_path | relative_url }}">Older posts</a>{% endif %}
</nav>
{% endif %}

</div>
