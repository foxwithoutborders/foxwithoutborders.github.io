---
layout: page
title: Planning
permalink: /planning/
description: "Practical notes for a motorcycle trip through South America: buying and selling a bike in Colombia, servicing, riding, costs, beds and documents."
---

Notes that apply across countries rather than to one of them.

{% assign groups = "Before you go|Buying and selling a motorcycle in Colombia|Costs|Riding|On the road|Keeping the bike running" | split: "|" %}
{% for g in groups %}
## {{ g }}

{% assign notes = site.pages | where: "group", g | sort: "order", "last" %}{% assign servicing_done = false %}{% for p in notes %}{% if p.servicing %}{% unless servicing_done %}{% assign servicing_done = true %}{% assign shops = notes | where_exp: "n", "n.servicing" %}- {% for s in shops %}**[{{ s.servicing }}]({{ s.url | relative_url }})**{% unless forloop.last %} · {% endunless %}{% endfor %}: Servicing the bike, country by country.
{% endunless %}{% else %}- **[{{ p.title }}]({{ p.url | relative_url }})**{% if p.summary %}: {{ p.summary }}{% endif %}
{% endif %}{% endfor %}
{% endfor %}
