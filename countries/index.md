---
layout: page
title: Countries
permalink: /countries/
description: "Country notes from a 2026 motorcycle trip through Colombia, Ecuador, Peru, Chile and Argentina: borders, insurance, tolls, roads and rules, with dates."
---

Country notes: what the rules say, what happened at the border, and what I experienced
on the road. Each item carries a date and says what kind of evidence it is.

{% assign notes = site.pages | where_exp: "p", "p.path contains 'countries/'" | where_exp: "p", "p.path != 'countries/index.md'" | sort: "title" %}
{% for p in notes %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
