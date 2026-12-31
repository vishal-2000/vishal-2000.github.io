---
permalink: /blog/
layout: barron
title: "Blog"
---

{% include base_path %}
<div class="jb-section">
  <h2 class="jb-heading">Blog</h2>
  <p class="jb-blog__intro">Longer write-ups on physics engines, simulation, and robot learning.</p>

  <ul class="jb-posts">
  {% for post in site.data.blog %}
    <li>
      <div class="jb-posts__line"><a class="jb-posts__title" href="{{ post.url }}">{{ post.title }}</a><span class="jb-posts__date">{{ post.date | date: "%b %Y" }}</span></div>
      <div class="jb-posts__desc">{{ post.tagline }}</div>
    </li>
  {% endfor %}
  </ul>
</div>
