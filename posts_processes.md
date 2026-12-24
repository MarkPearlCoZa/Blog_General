---
layout: page
title: Processes
permalink: /processes/
category: Process
---
{% include menu_placeholder %}
{% include setup %}

<h1>Processes</h1>

{% assign alphabeticalPosts = site.posts | sort:"title" %}

<ul>
  {% for post in alphabeticalPosts  %}
    {% if post.category == 'Process' %}
    <li><a href="{{ BASE_PATH }}{{ post.url }}">{{ post.title }}</a></li>
    {% endif %}
  {% endfor %}
</ul>
