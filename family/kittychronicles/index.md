---
layout: page
title: Kitty Chronicles Volume 1
permalink: /family/kittychronicles/
---

Bedtime Bible stories starring Uncle Jonathan, his three fearless nieces and nephews, and (of course) the kittens who keep sneaking into the plot.

<p style="font-size:0.9em;color:#666;"><a href="{{ '/family/' | relative_url }}">&larr; Back to Family</a></p>

---

<link rel="stylesheet" href="{{ '/assets/css/kitty-chronicles.css' | relative_url }}">

{% assign stories = site.kittychronicles | sort: "order" %}

<div class="kitty-story-grid">
{% for story in stories %}
{% unless story.volume == 2 %}
{% include kitty-story-card.html story=story %}
{% endunless %}
{% endfor %}
</div>
