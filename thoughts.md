---
layout: default
title: thoughts
weight: 3
---

## thoughts

<div class="news">
{% assign items = site.thoughts | sort: "date" | reverse %}
{% for post in items %}
  <div class="news-item">
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <div>
      <p>{{ post.date | date_to_string }}</p>
      {{ post.excerpt }}
    </div>
  </div>
  <hr style="border: 1px solid; width: 100%;">
{% endfor %}
</div>

<p><a href="{{ '/thoughts/feed.xml' | relative_url }}">RSS feed</a></p>
