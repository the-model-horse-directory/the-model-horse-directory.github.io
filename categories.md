---
layout: page
title: Categories
permalink: /categories/
---

<h3>Link Types</h3>
<ul>
  {% for category in site.data["link-types-categories"].categories %}
  <li>{{ category.name }}</li>
  <ul>
    {% for item in category.items %}
    <li>{{ item }}</li>
    {% endfor %}
  </ul>
  {% endfor %}
</ul>

<h3>Content Types</h3>
<ul>
  {% for type in site.data["content-types-categories"].content_types %}
    <li>{{ type }}</li>
  {% endfor %}
</ul>

<h3>Model Horse Types</h3>
<ul>
  {% for manufacturer in site.data["manufacturer-categories"].manufacturers %}
    <li>{{ manufacturer }}</li>
  {% endfor %}
</ul>

<h3>Marketplace Type</h3>
<ul>
  {% for type in site.data["marketplace-categories"].marketplace_types %}
    <li>{{ type }}</li>
  {% endfor %}
</ul>

<h3>Restriction Type</h3>
<ul>
  {% for type in site.data["restriction-categories"].restriction_types %}
    <li>{{ type }}</li>
  {% endfor %}
</ul>