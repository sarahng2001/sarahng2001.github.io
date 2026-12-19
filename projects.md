---
layout: page
emoji: "💻"
title: Projects
intro: Things I build, mostly AI for healthcare, plus code experiments and side projects.
hero_class: hero-projects
permalink: /projects/
---
{% include project-cards.html projects=site.data.projects %}

<h2 class="list-title">📝 Posts about my projects</h2>
{% include post-cards.html posts=site.categories.projects %}
