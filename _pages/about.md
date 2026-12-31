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
{% capture hero_list %}{% assign hero_names = 'hero-2,hero-4' | split: ',' %}{% for n in hero_names %}{{ hero_dir }}{{ n }}.jpg{% unless forloop.last %},{% endunless %}{% endfor %}{% endcapture %}

<div class="jb-header">
  <div class="jb-header__text">
    <p class="jb-name">{{ author.name }}</p>

    <p>I'm an MS student in Robotics at <a href="https://www.cmu.edu/">Carnegie Mellon University</a>, advised by <a href="https://www.cs.cmu.edu/~dpathak/">Deepak Pathak</a>. I'm broadly interested in understanding and scaling intelligence (robots) and physics engines.</p>

    <p>Before CMU, I spent two years as a research assistant at <a href="https://www.iiit.ac.in/">IIIT&nbsp;Hyderabad</a> on physics engines, RL, and diffusion models, advised by <a href="https://scholar.google.com/citations?user=QDuPGHwAAAAJ">K.&nbsp;Madhava&nbsp;Krishna</a>, <a href="https://makarandtapaswi.github.io/">Makarand&nbsp;Tapaswi</a>, <a href="https://petrikvladimir.github.io/">Vladimir&nbsp;Petrik</a>, and <a href="https://sites.google.com/view/akslab">Arun&nbsp;Kumar&nbsp;Singh</a>. I did my B.Tech in Computer Science, with Honors in Robotics, at IIIT Hyderabad.</p>

    <div class="jb-story">
      <p class="jb-story__title">How I Got Here</p>
      <p>I started out developing robot learning algorithms at <a href="https://www.iiit.ac.in/">IIIT&nbsp;Hyderabad</a>. To teach a robot to do a wide range of tasks, I needed to simulate how everyday objects behave, right down to how a shirt folds in a robot&rsquo;s hands. That led me to work on physics engines and eventually to help build <a href="https://skild.ai/blogs/steel">Steel</a> at <a href="https://www.skild.ai/">Skild AI</a>, in collaboration with NVIDIA.</p>

      <p>Having spent the last couple of years scaling simulation (with a fair bit of robot learning on the side), I&rsquo;m now bringing the two together to explore how far we can scale intelligence through interaction and deploy it in the real world. Along the way, I&rsquo;ve become increasingly interested in how we train large models. I find that larger models can be remarkably capable at robotics tasks, provided we train them the right way, with the right data. Figuring out what exactly that entails is a work in progress.</p>
    </div>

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
  <h2 class="jb-heading">Research Goals</h2>
  <p>I view robotics as being built on four foundational pillars: physics engines (simulators), robots, learning algorithms, and data. My current research focuses on physics engines and learning algorithms for contact-rich robotic tasks.</p>
  <p>Specifically, I aim to:</p>
  <ol class="jb-goals">
    <li>Design physics engines that maximize throughput and physical fidelity across diverse scenarios, with learning algorithms as their primary beneficiaries.</li>
    <li>Design learning algorithms that make the most of the capabilities of physics engines and available data.</li>
    <li>Bridge the gap between simulation and real-world deployment.</li>
  </ol>
</div>

<div class="jb-section">
  <h2 class="jb-heading">News</h2>
  <ul class="jb-news">
    <li><span class="jb-news__date">Dec 2026</span><span>Released <a href="https://www.skild.ai/blogs/loops-of-steel">Loops of Steel</a>: closed-loop linkages in <a href="https://github.com/skild-ai/steel">Steel</a> 0.4.0, simulated accurately at GPU scale.</span></li>
    <li><span class="jb-news__date">Jun 2026</span><span>Joined <a href="https://www.skild.ai/">Skild AI</a> as an intern, co-developing the <a href="https://www.skild.ai/blogs/steel">Steel</a> physics engine with NVIDIA.</span></li>
    <li><span class="jb-news__date">Aug 2025</span><span>Started my MS in Robotics at <a href="https://www.cmu.edu/">CMU</a>, working with <a href="https://www.cs.cmu.edu/~dpathak/">Deepak Pathak</a> on physics engines and sim2real.</span></li>
    <li><span class="jb-news__date">Aug 2025</span><span><a href="https://guided-polynomial-diffusion.github.io/">GPD</a> published at IEEE CASE 2025.</span></li>
    <li><span class="jb-news__date">Jun 2024</span><span>Started reviewing for IROS 2024, CoRL 2024, IROS 2025, CASE 2025 and ICRA 2026.</span></li>
    <li><span class="jb-news__date">May 2024</span><span><a href="https://ensemble-of-costs-diffusion.github.io/">EDMP</a> published at IEEE ICRA 2024, with oral presentations at the CoRL 2023 PRL and ICRA 2024 Cooking Robotics workshops.</span></li>
    <li><span class="jb-news__date">Aug 2023</span><span>Disentangling Planning and Control for Non-prehensile Tabletop Manipulation published at IEEE CASE 2023.</span></li>
    <li><span class="jb-news__date">May 2023</span><span>Graduated from IIIT Hyderabad with a B.Tech (Honors in Robotics), and received the <span class="jb-award">Dean's Research List</span> award.</span></li>
    <li><span class="jb-news__date">May 2022</span><span>Our team won <span class="jb-award">3rd place in OCRTOC 2022</span>, the robotics challenge at IEEE ICRA 2022, and USD 1,000 in prize money.</span></li>
  </ul>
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
</div>

{% include barron-pubs.html %}

<div class="jb-section">
  <h2 class="jb-heading">Recent Education &amp; Experience</h2>
  <div class="jb-affils jb-affils--4">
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
    <a class="jb-affil" href="https://www.iiit.ac.in/">
      <span class="jb-affil__logo"><img src="{{ base_path }}/images/affiliations/iiith.png" alt="IIIT Hyderabad"></span>
      <span class="jb-affil__name">IIIT Hyderabad</span>
      <span class="jb-affil__role">Research Assistant</span>
      <span class="jb-affil__dates">May 2023 – Sep 2025</span>
    </a>
    <a class="jb-affil" href="https://www.iiit.ac.in/">
      <span class="jb-affil__logo"><img src="{{ base_path }}/images/affiliations/iiith.png" alt="IIIT Hyderabad"></span>
      <span class="jb-affil__name">IIIT Hyderabad</span>
      <span class="jb-affil__role">B.Tech (Honors), Computer Science</span>
      <span class="jb-affil__dates">Aug 2019 – May 2023</span>
    </a>
  </div>
</div>

<div class="jb-section">
  <h2 class="jb-heading">Miscellanea</h2>
  <p>Off the clock, I run, train in tennis, and play squash and table tennis. Football was once part of the rotation too, until geography intervened.</p>
  <p>Here's what I'm <a href="{{ base_path }}/reading/">reading</a>.</p>
</div>
