---
layout: single
title: Notes
permalink: /notes/
---

<p class="page-intro">Expository writing, seminar notes, and course notes, written up in LaTeX.</p>

{% if site.data.expository.size > 0 %}
## Expository writing

{% for note in site.data.expository %}
<article class="reading-entry">
<p class="entry-meta">{{ note.date | date: "%B %-d, %Y" }}</p>
<h2><a href="{{ note.pdf | relative_url }}">{{ note.title }}</a> <span class="file-tag">PDF</span></h2>
<p class="source-status">{% if note.context %}{{ note.context }}{% endif %}{% if note.updated %}{% if note.context %} · {% endif %}Updated {{ note.updated | date: "%B %-d, %Y" }}{% endif %}{% if note.pages %} · {{ note.pages }} pages{% endif %}</p>
</article>
{% endfor %}
{% endif %}

## Seminar notes

{% for note in site.data.seminars %}
<article class="reading-entry">
<p class="entry-meta">{{ note.date | date: "%B %-d, %Y" }}</p>
<h2><a href="{{ note.pdf | relative_url }}">{{ note.title }}</a> <span class="file-tag">PDF</span></h2>
<p class="entry-series">{% if note.series_url %}<a href="{{ note.series_url }}">{{ note.series }}</a>{% else %}{{ note.series }}{% endif %} · Organized by <a href="{{ note.host_url }}">{{ note.host }}</a></p>
{% if note.updated %}<p class="source-status">Updated {{ note.updated | date: "%B %-d, %Y" }}{% if note.pages %} · {{ note.pages }} pages{% endif %}.</p>{% endif %}
</article>
{% endfor %}

## Course notes

{% for c in site.data.courses %}
<article class="reading-entry">
<p class="entry-meta">{{ c.term | upcase }} · {{ c.school | upcase }}</p>
<h2>{% if c.pdf %}<a href="{{ c.pdf | relative_url }}">{{ c.title }}</a> <span class="file-tag">PDF</span>{% else %}{{ c.title }}{% endif %}</h2>
<p class="source-status">{% if c.status %}{{ c.status }}{% else %}{% if c.code %}{{ c.code }} · {% endif %}{{ c.instructor }}{% if c.updated %} · Updated {{ c.updated | date: "%B %-d, %Y" }}{% endif %}{% if c.pages %} · {{ c.pages }} pages{% endif %}.{% endif %}</p>
</article>
{% endfor %}
