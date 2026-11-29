---
permalink: /reading/
layout: barron
title: "Reading"
---

<div class="jb-section">
  <h2 class="jb-heading">Currently reading</h2>
  <ul class="jb-list">
  {% for book in site.data.books.currently %}
    <li><em>{{ book.title }}</em>, {{ book.author }}</li>
  {% endfor %}
  </ul>
</div>

<div class="jb-section">
  <h2 class="jb-heading">Read</h2>
  <ul class="jb-list">
  {% for book in site.data.books.read %}
    <li><em>{{ book.title }}</em>, {{ book.author }}</li>
  {% endfor %}
  </ul>
</div>
