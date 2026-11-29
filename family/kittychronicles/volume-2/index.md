---
layout: page
title: Kitty Chronicles Volume 2
permalink: /family/kittychronicles/volume-2/
---

Four new illustrated Bible adventures with Uncle Jonathan, Hadley, Grayson, Colton and a kitten who always seems to arrive just in time. A new story is released every Monday.

<p style="font-size:0.9em;color:#666;"><a href="{{ '/family/' | relative_url }}">&larr; Back to Family</a></p>

---

<link rel="stylesheet" href="{{ '/assets/css/kitty-chronicles.css' | relative_url }}">

{% assign stories = site.kittychronicles | where: "volume", 2 | sort: "order" %}
{% assign now_seconds = site.time | date: "%s" | plus: 0 %}
{% assign next_story = nil %}

<div class="kitty-story-grid">
{% for story in stories %}
  {% assign story_seconds = story.date | date: "%s" | plus: 0 %}
  {% if story_seconds <= now_seconds %}
{% include kitty-story-card.html story=story show_date=true %}
  {% elsif next_story == nil %}
    {% assign next_story = story %}
  {% endif %}
{% endfor %}
</div>

{% if next_story %}
<aside style="margin-top:1em;padding:1em 1.15em;border-left:4px solid #6f8f3d;background:#f6f8f1;">
  <strong>Next adventure:</strong> {{ next_story.title }} arrives {{ next_story.date | date: "%A, %B %-d" }}.
</aside>
{% else %}
<p style="margin-top:1em;color:#555;"><em>All four Volume 2 adventures are now available.</em></p>
{% endif %}
