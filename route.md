---
layout: page
title: Route
permalink: /route/
description: "Map of the motorcycle loop from Medellín to Ushuaia and back, July to December 2026, through Colombia, Ecuador, Peru, Chile and Argentina."
---

From Medellín to Ushuaia and back to Medellín, July to December 2026: southbound in red,
northbound in blue, and in purple where I rode the same road twice. The diamonds mark the
border crossings.

![Map of the route from Medellín to Ushuaia and back, through Colombia, Ecuador, Peru, Chile and Argentina]({{ '/assets/images/route/route-map.jpg' | relative_url }})

The line is drawn from the locations of my photos and the towns I passed, joined by straight
lines. It shows the route, not an exact GPS track, and it gives no distances.

Country outlines: [Natural Earth](https://www.naturalearthdata.com/) (public domain).

## The stories in travel order

To read the trip from the beginning, start at the top. Each story also ends with a link to
the next one.

{% assign stories = site.posts | reverse %}
{% for p in stories %}{{ forloop.index }}. {{ p.date | date: "%B %Y" }} · [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
