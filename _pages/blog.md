---
layout: page
title: blog
permalink: blog
description: 
nav: true
nav_order: 3
---

{% for post in site.posts %}
<tr>
  <th scope="row">{{ post.date | date: "%b %-d, %Y" }}</th>
  <td>
    {% if post.external_link %}
      <a href="{{ post.external_link }}" target="_blank" rel="noopener noreferrer">
        {{ post.title }}
      </a>
    {% else %}
      <a class="post-link" href="{{ post.url | relative_url }}">
        {{ post.title }}
      </a>
    {% endif %}
  </td>
</tr>
{% endfor %}