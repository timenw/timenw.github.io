---
layout: default
title: Blog
---

<section class="section">
  <div class="wrapper">
    <div class="section-header">
      <span class="section-tag">// Blog</span>
      <h2 class="section-title">All Posts</h2>
      <p class="section-desc">Thoughts on technology, engineering, and innovation</p>
    </div>
    <div class="post-list">
      {% for post in site.posts %}
      <div class="post-item">
        <span class="post-date">{{ post.date | date: "%b %d, %Y" }}</span>
        <div class="post-info">
          <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 150 }}</p>
        </div>
      </div>
      {% endfor %}
    </div>
  </div>
</section>
