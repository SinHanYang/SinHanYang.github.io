---
layout: page
title: blog
permalink: blog
description: 
nav: true
nav_order: 3
---

<table class="table">
  <tbody>
    {% for post in site.posts %}
    <tr>
      <td style="white-space: nowrap; width: 140px; padding-right: 1.5rem;">
        {{ post.date | date: "%B %-d, %Y" }}
      </td>
      <td>
        {% if post.external_link %}
          <a href="{{ post.external_link }}" target="_blank" rel="noopener noreferrer">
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