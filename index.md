---
---

{% assign home = site.data["home-content"] %}
<style>
  header[data-big] {
    background: #f2f1f8;
    color: #17171c;
    padding: 1.25rem clamp(1rem, 4vw, 3rem);
  }

  header[data-big] a {
    color: #17171c;
  }

  header[data-big] .title-text {
    display: none;
  }

  header[data-big] .logo,
  header[data-big] .logo img {
    width: clamp(180px, 28vw, 380px);
    height: auto;
  }

  .wu-intro {
    padding: clamp(2rem, 6vw, 4rem) 1.25rem;
    background: #f2f1f8;
    color: #17171c;
    text-align: center;
  }

  .wu-intro h1 {
    margin: 0 0 1.25rem;
    font-size: clamp(2rem, 4vw, 3.25rem);
    font-weight: 800;
    line-height: 1.2;
  }

  .wu-intro p {
    max-width: 65ch;
    margin: 0 auto;
    line-height: 1.75;
  }
</style>

<div class="wu-intro">
  <h1>Welcome to the Wu Lab<br>at Scripps Research</h1>
  <p>{{ home.sections[1].text | escape }}</p>
</div>


## Our Research Focus

{{ home.sections[5].text }}

## Latest News & Events

{% for item in home.news_gallery %}
  {% assign photo = item.uri | prepend: "/wix-home/" %}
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
