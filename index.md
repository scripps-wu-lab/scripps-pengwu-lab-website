---
---

{% assign home = site.data["home-content"] %}
{% assign logo = "/images/wix-home/4bddcf_3bc1eef2bd2749f6a623ee13c47308d2~mv2.jpg" %}
{% assign logo_file = site.static_files | where: "path", logo | first %}

# Welcome to the Wu Lab at Scripps Research

{% if logo_file %}
![Wu Lab logo]({{ logo | relative_url }})
{% endif %}

{{ home.sections[3].text }}

[Our research]({{ "/research/" | relative_url }}) · [Meet the team]({{ "/team/" | relative_url }})

## Our Research Focus

{{ home.sections[5].text }}

## Latest News & Events

{% for item in home.news_gallery %}
  {% assign photo = item.uri | prepend: "/images/wix-home/" %}
  {% assign photo_file = site.static_files | where: "path", photo | first %}
  <figure>
    {% if photo_file %}
    <img src="{{ photo | relative_url }}" alt="{{ item.title | escape }}" loading="lazy">
    {% endif %}
    <figcaption>
      <strong>{{ item.title | escape }}</strong>
      {% if item.description and item.description != "" %}
      <p>{{ item.description | escape }}</p>
      {% endif %}
    </figcaption>
  </figure>
{% endfor %}
