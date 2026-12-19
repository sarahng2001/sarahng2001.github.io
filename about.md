---
layout: page
emoji: "👋"
title: About me
intro: A little about who I am and what I work on.
hero_class: hero-about
permalink: /about/
---
<div class="about">
  <div class="about-side">
    {% include avatar.html size="lg" %}
    {% include social.html %}
  </div>
  <div class="about-text" markdown="1">

Hi, I'm Sara. I'm a Master's student in Computer Engineering in Istanbul. I work on computer vision and machine learning, mostly for medical images and health data.

Right now I'm building my first AI agent: a tool that looks at an X-ray, finds fractures with a YOLO model and writes a short report in plain English. The code is on my GitHub.

I started this blog to keep a record of what I build, what I learn and the places I see. If something here helps you, I'd love to hear about it.

## 🛠️ What I work with

<ul class="chips chips-lg">{% for s in site.data.skills %}<li>{{ s }}</li>{% endfor %}</ul>

## 🌱 Currently

- 🦴 Building and improving my fracture report agent
- 🎓 Finishing my Master's degree
- 🇹🇷 Learning Turkish

## 📬 Get in touch

The best way to reach me is by email: [{{ site.email }}](mailto:{{ site.email }}). You can also find me on [GitHub](https://github.com/{{ site.github_username }}).

</div>
</div>
