---
layout: page
title: Categories
permalink: /categories/
---

<h3>Link Types</h3>
<ul>
  {% for category in site.data["link-types-categories"].categories %}
    <li>
      {{ category.name }}
      <ul>
        {% for item in category.items %}
          <li>
            {% assign icon_data = site.data.icon-mappings.icons[item] %}
            {% if icon_data %}
              <img src="{{ '/assets/svgs/' | append: icon_data.icon | relative_url }}" alt="{{ icon_data.alt | escape }}" title="{{ icon_data.alt | escape }}" class="social-icon">
            {% endif %}
            {{ item }}
          </li>
        {% endfor %}
      </ul>
    </li>
  {% endfor %}
</ul>

<h3>Content Types</h3>
<ul>
  {% for type in site.data["content-types-categories"].content_types %}
    <li>
      {% assign icon_data = site.data.icon-mappings.icons[type] %}
      {% if icon_data %}
        <img src="{{ '/assets/svgs/' | append: icon_data.icon | relative_url }}" alt="{{ icon_data.alt | escape }}" title="{{ icon_data.alt | escape }}" class="social-icon">
      {% endif %}
      {{ type }}
    </li>
  {% endfor %}
</ul>

<h3>Marketplace Type</h3>
<ul>
  {% for type in site.data["marketplace-categories"].marketplace_types %}
    <li>
      {% assign icon_data = site.data.icon-mappings.icons[type] %}
      {% if icon_data %}
        <img src="{{ '/assets/svgs/' | append: icon_data.icon | relative_url }}" alt="{{ icon_data.alt | escape }}" title="{{ icon_data.alt | escape }}" class="social-icon">
      {% endif %}
      {{ type }}
    </li>
  {% endfor %}
</ul>

<h3>Restriction Type</h3>
<ul>
  {% for type in site.data["restriction-categories"].restriction_types %}
    <li>
      {% assign icon_data = site.data.icon-mappings.icons[type] %}
      {% if icon_data %}
        <img src="{{ '/assets/svgs/' | append: icon_data.icon | relative_url }}" alt="{{ icon_data.alt | escape }}" title="{{ icon_data.alt | escape }}" class="social-icon">
      {% endif %}
      {{ type }}
    </li>
  {% endfor %}
</ul>

<h3>Model Horse Types</h3>
<ul>
  {% for manufacturer in site.data["manufacturer-categories"].manufacturers %}
    <li>
      {% assign icon_data = site.data.icon-mappings.icons[manufacturer] %}
      {% if icon_data %}
        <img src="{{ '/assets/svgs/' | append: icon_data.icon | relative_url }}" alt="{{ icon_data.alt | escape }}" title="{{ icon_data.alt | escape }}" class="social-icon">
      {% endif %}
      {{ manufacturer }}
    </li>
  {% endfor %}
</ul>