---
layout: page
title: blog
permalink: blog
nav: true
nav_order: 3
---

<table class="blog-table">
  <tbody>
    {% for post in site.posts %}
    <tr>
      <td>
        {{ post.date | date: "%B %-d, %Y" }}
      </td>
      <td>
        {% if post.redirect %}
          <a href="{{ post.redirect }}" target="_blank" rel="noopener noreferrer">
            {{ post.title }}
          </a>
        {% else %}
          <a href="{{ post.url | relative_url }}">
            {{ post.title }}
          </a>
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>