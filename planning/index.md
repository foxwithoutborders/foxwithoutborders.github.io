---
layout: page
title: Planning
permalink: /planning/
description: "Practical notes for a motorcycle trip through South America: buying and selling a bike in Colombia, servicing, riding, costs, beds and documents."
---

Notes that apply across countries rather than to one of them.

{% assign groups = "Buying and selling the bike|Keeping the bike running|Riding|On the road" | split: "|" %}
{% for g in groups %}
## {{ g }}

{% assign notes = site.pages | where: "group", g | sort: "title" %}{% for p in notes %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
{% endfor %}
