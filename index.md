---
layout: single
title: Hongli Ye
excerpt: Mathematics undergraduate at SUSTech.
---

I am an undergraduate student in Mathematics at the [Southern University of Science and Technology](https://www.sustech.edu.cn/), where I began my B.Sc. in 2023.

During the Fall 2026 semester, I am a visiting student at the [University of Zürich](https://www.uzh.ch/en.html).

My interests include geometric topology, differential geometry, and geometric analysis. Outside mathematics, I enjoy volleyball and traveling.

<a href="&#109;&#97;&#105;&#108;&#116;&#111;&#58;&#104;&#111;&#110;&#103;&#108;&#105;&#46;&#121;&#101;&#64;&#117;&#122;&#104;&#46;&#99;&#104;">Email</a> · [GitHub](https://github.com/hongliye7458) · [More about me](/about/)

## Notes

I enjoy writing up mathematics in LaTeX: expository notes, seminar talks, and courses.

<ul class="simple-list">
{% for note in site.data.expository limit:2 %}
<li><a href="{{ note.pdf | relative_url }}">{{ note.title }}</a><span class="list-date">Expository · {{ note.date | date: "%b %Y" }}</span></li>
{% endfor %}
{% for note in site.data.seminars limit:2 %}
<li><a href="{{ note.pdf | relative_url }}">{{ note.title }}</a><span class="list-date">Seminar · {{ note.series }}</span></li>
{% endfor %}
{% for c in site.data.courses limit:3 %}
<li>{% if c.pdf %}<a href="{{ c.pdf | relative_url }}">{{ c.title }}</a>{% else %}{{ c.title }} <span class="availability">(Ongoing)</span>{% endif %}<span class="list-date">Course · {{ c.term }} · {{ c.school }}</span></li>
{% endfor %}
</ul>

[All notes](/notes/)

## Blog

Travel experiences, everyday life, and occasional thoughts.

<ul class="simple-list">
{% for post in site.posts limit:3 %}
<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><span class="list-date">{{ post.date | date: "%b %-d, %Y" }}</span></li>
{% endfor %}
</ul>
