---
layout: page
title: blog
permalink: blog
nav: true
nav_order: 3
---

<div>
  {% for post in site.posts %}
    <div style="display: grid; grid-template-columns: 140px 1fr; column-gap: 1.5rem; align-items: baseline; margin-bottom: 0.5rem;">
      <span style="white-space: nowrap;">
        {{ post.date | date: "%B %-d, %Y" }}
      </span>
      <span>
        {% if post.redirect %}
          <a href="{{ post.redirect }}" target="_blank" rel="noopener noreferrer">
            {{ post.title }}
          </a>
        {% else %}
          <a href="{{ post.url | relative_url }}">
            {{ post.title }}
          </a>
        {% endif %}
      </span>
    </div>
  {% endfor %}
</div>