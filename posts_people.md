---
layout: page
title: People
permalink: /people/
category: Soft
---
{% include menu_placeholder %}
{% include setup %}

<h1>People</h1>

{% assign alphabeticalPosts = site.posts | sort:"title" %}

<ul>
  {% for post in alphabeticalPosts  %}
    {% if post.category == 'Soft' %}
    <li><a href="{{ BASE_PATH }}{{ post.url }}">{{ post.title }}</a></li>
    {% endif %}
  {% endfor %}
</ul>
