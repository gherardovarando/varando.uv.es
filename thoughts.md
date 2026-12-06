---
layout: default
title: thoughts
weight: 3
---

## thoughts

#### How and why?

A collection of thoughts and stuff: research ideas, thoughts about academia and teaching, and things I might find interesting as a statistician/data scientist/professor.

No AI generated content here, I am not against AI, but I am doing this also to make a small effort to keep writing something.
I will use AI to copy and format notes and writing from my tablet to the final format, and occasionally to check grammar.

Feel free to contact me at [gherardo.varando@uv.es](mailto:gherardo.varando@uv.es) if you have corrections, suggestions, doubts, criticisms.

<hr style="border: 1px solid; width: 100%;">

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
