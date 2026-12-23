---
layout: page
title: Media
permalink: /media/
category: Media
---
{% include menu_placeholder %}
{% include setup %}

<h1>Media</h1>

{% assign alphabeticalPosts = site.posts | sort:"title" %}

<ul>
  {% for post in alphabeticalPosts  %}
    {% if post.category == 'Media' %}
    <li><a href="{{ BASE_PATH }}{{ post.url }}">{{ post.title }}</a></li>
    {% endif %}
  {% endfor %}
</ul>
