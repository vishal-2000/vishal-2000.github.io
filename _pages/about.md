---
permalink: /
layout: barron
title: "Vishal Reddy Mandadi"
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}
{% assign author = site.author %}
{% assign hero_dir = '/images/profile/' | prepend: base_path %}
{% capture hero_list %}{% for n in (2..4) %}{{ hero_dir }}hero-{{ n }}.jpg{% unless forloop.last %},{% endunless %}{% endfor %}{% endcapture %}

<div class="jb-header">
  <div class="jb-header__text">
    <p class="jb-name">{{ author.name }}</p>

    <p>I'm an MS Robotics student at <a href="https://www.cmu.edu/">Carnegie Mellon</a>, in <a href="https://www.cs.cmu.edu/~dpathak/">Deepak Pathak</a>'s lab, where I work on robot learning and physics engines.</p>

    <p>Before that, I spent a few years doing research at <a href="https://www.iiit.ac.in/">IIIT&nbsp;Hyderabad</a> on motion planning with diffusion models, manipulation, and tabletop perception, advised by <a href="https://scholar.google.com/citations?user=QDuPGHwAAAAJ">K.&nbsp;Madhava&nbsp;Krishna</a>, <a href="https://scholar.google.com/citations?user=P2h0OVAAAAAJ">Arun&nbsp;Kumar&nbsp;Singh</a>, <a href="https://scholar.google.com/citations?user=GFnEEloAAAAJ">Makarand&nbsp;Tapaswi</a>, and <a href="https://scholar.google.com/citations?user=L5l5jqEAAAAJ">Vladimir&nbsp;Petrik</a>. I did my B.Tech in Computer Science at IIIT-H.</p>

    <p class="jb-links">
      <a href="mailto:{{ author.email }}">Email</a> &nbsp;/&nbsp;
      <a href="{{ author.googlescholar }}">Scholar</a> &nbsp;/&nbsp;
      <a href="https://twitter.com/{{ author.twitter }}">Twitter</a> &nbsp;/&nbsp;
      <a href="https://github.com/{{ author.github }}">Github</a> &nbsp;/&nbsp;
      <a href="https://www.linkedin.com/in/{{ author.linkedin }}">LinkedIn</a>
    </p>
  </div>
  <div class="jb-header__photo">
    <img id="hero-photo" src="{{ hero_dir }}hero-2.jpg" data-photos="{{ hero_list }}" alt="{{ author.name }}">
    <script>
      (function () {
        var img = document.getElementById('hero-photo');
        var pics = (img.getAttribute('data-photos') || '').split(',').filter(Boolean);
        if (pics.length) { img.src = pics[Math.floor(Math.random() * pics.length)]; }
      })();
    </script>
  </div>
</div>

<div class="jb-section">
  <h2 class="jb-heading">Education &amp; Experience</h2>
  <div class="jb-affils">
    <a class="jb-affil" href="https://www.iiit.ac.in/">
      <span class="jb-affil__logo"><img src="{{ base_path }}/images/affiliations/iiith.png" alt="IIIT Hyderabad"></span>
      <span class="jb-affil__name">IIIT Hyderabad</span>
      <span class="jb-affil__role">B.Tech (Honors), Computer Science</span>
      <span class="jb-affil__dates">Aug 2019 – May 2023</span>
    </a>
    <a class="jb-affil" href="https://www.cmu.edu/">
      <span class="jb-affil__logo"><img src="{{ base_path }}/images/affiliations/cmu.png" alt="Carnegie Mellon University"></span>
      <span class="jb-affil__name">Carnegie Mellon University</span>
      <span class="jb-affil__role">MS in Robotics</span>
      <span class="jb-affil__dates">Aug 2025 – May 2027</span>
    </a>
    <a class="jb-affil" href="https://www.skild.ai/">
      <span class="jb-affil__logo"><img src="{{ base_path }}/images/affiliations/skild.svg" alt="Skild AI"></span>
      <span class="jb-affil__name">Skild AI</span>
      <span class="jb-affil__role">Intern</span>
      <span class="jb-affil__dates">Summer 2026</span>
    </a>
  </div>
</div>

<div class="jb-section">
  <h2 class="jb-heading">Product</h2>
</div>

<div class="jb-pubs">
  <div class="jb-pub jb-pub--highlight">
    <div class="jb-pub__media">
      <video autoplay loop muted playsinline preload="metadata" poster="{{ base_path }}/images/research/steel-teaser-poster.jpg">
        <source src="{{ base_path }}/images/research/steel-teaser.mp4" type="video/mp4">
      </video>
    </div>
    <div class="jb-pub__body">
      <a href="https://www.skild.ai/blogs/steel"><span class="jb-papertitle">Steel: Scaling Simulation Across Robots, Tasks, and Worlds</span></a>
      <br>
      <em>Skild AI, in collaboration with NVIDIA</em>, 2026
      <br>
      <a href="https://www.skild.ai/blogs/steel">blog</a> /
      <a href="https://github.com/skild-ai/steel">code</a> /
      <a href="https://github.com/skild-ai/steel/tree/main/examples">examples</a> /
      <a href="https://github.com/newton-physics/newton">Steel on Newton</a>
      <p>Worked on Steel with the Skild AI team, in collaboration with NVIDIA. Steel is a GPU-accelerated rigid-body dynamics solver for the open-source Newton physics engine.</p>
    </div>
  </div>
</div>

<div class="jb-section">
  <h2 class="jb-heading">Research</h2>
  <p>I view robotics as being built on four foundational pillars: physics engines (simulators), robots, learning algorithms, and data. My current research focuses on physics engines and learning algorithms for contact-rich robotic tasks.</p>
  <p>Specifically, I aim to:</p>
  <ol class="jb-goals">
    <li>Design physics engines that maximize throughput and physical fidelity across diverse scenarios, with learning algorithms as their primary beneficiaries.</li>
    <li>Design learning algorithms that make the most of the capabilities of physics engines and available data.</li>
    <li>Bridge the gap between simulation and real-world deployment.</li>
  </ol>
</div>

{% include barron-pubs.html %}

<div class="jb-section">
  <h2 class="jb-heading">Miscellanea</h2>
  <p>Off the clock, I run, train in tennis, and play squash and table tennis. Football was once part of the rotation too, until geography intervened.</p>
  <p>Here's what I'm <a href="{{ base_path }}/reading/">reading</a>.</p>
</div>
