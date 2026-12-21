---
---
{% assign home = site.data["home-content"] %}
<style>
  body:has(.wu-home) { background: #f1f1f9; }
  main:has(.wu-home) > section.background {
    width: 100%;
    max-width: none;
    padding: 0;
    background: #f1f1f9;
  }
  header[data-big].background {
    flex-direction: row;
    justify-content: space-between;
    gap: 1rem 2rem;
    padding: 1.25rem clamp(1rem, 8vw, 9rem);
    background: #f1f1f9;
    border-bottom: 1px solid #25252b;
    box-shadow: none;
  }
  header[data-big].background::before { background-image: none; }
  header[data-big] .home { flex: 0 1 auto; }
  header[data-big] .title-text { display: none; }
  header[data-big] .logo,
  header[data-big] .logo img {
    width: clamp(185px, 28vw, 440px);
    height: auto;
  }
  header[data-big] nav {
    gap: .35rem clamp(.5rem, 1.5vw, 1.75rem);
    text-transform: none;
  }
  header[data-big] nav a { color: #17171c; }
  header[data-big] nav a[aria-current="page"] { color: #3948a0; }
  .wu-home { color: #17171c; }
  .wu-home .wu-center {
    padding: clamp(2.5rem, 6vw, 5rem) 1.25rem;
    text-align: center;
  }
  .wu-home .wu-welcome h1,
  .wu-home h2,
  .wu-home h3 {
    text-transform: none;
    letter-spacing: normal;
  }
  .wu-home .wu-welcome h1 {
    font-size: clamp(2rem, 4vw, 3.2rem);
    line-height: 1.25;
    font-weight: 800;
    margin: 0 0 1.4rem;
  }
 .wu-home .wu-center h2 {
  margin: 0 0 1.25rem;
  text-align: center;
}
  .wu-home .wu-center p {
    max-width: 64ch;
    margin: 0 auto;
    text-align: center;
    line-height: 1.8;
  }
  .wu-home .wu-button {
    display: inline-block;
    margin-top: 1.6rem;
    padding: .65rem 1.6rem;
    background: #3948a0;
    color: #fff;
    text-decoration: none;
  }
  .wu-home .wu-news { padding: 2.5rem 1rem 4rem; }
  .wu-home .wu-news > h2 {
    display: flex;
    align-items: center;
    gap: 1rem;
    text-align: center;
    margin: 0 auto 1.6rem;
    max-width: 76rem;
  }
  .wu-home .wu-news > h2::before,
  .wu-home .wu-news > h2::after {
    content: "";
    flex: 1;
    border-top: 1px solid #55555e;
  }
  .wu-home .wu-gallery {
    display: grid;
    --news-columns: 4;
    grid-template-columns: repeat(var(--news-columns), minmax(0, 1fr));
    gap: 1rem;
    align-items: start;
    margin: 0 auto;
    max-width: 60rem;
  }
  .wu-home figure {
    display: block;
    margin: 0;
    min-width: 0;
    background: #fff;
    border: 1px solid #dedee4;
    box-shadow: 0 2px 5px #17171c14;
  }
  .wu-home figure img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
  }
  .wu-home figcaption {
    display: block;
    padding: .8rem;
    text-align: left;
  }
  .wu-home figcaption h3 { font-size: 1rem; margin: 0; }
  .wu-home figcaption p {
    margin: .35rem 0 0;
    font-size: .85rem;
    line-height: 1.45;
    text-align: left;
  }
  @media (max-width: 780px) {
    .wu-home .wu-gallery { --news-columns: 2; }
  }
  @media (max-width: 460px) {
    .wu-home .wu-gallery { --news-columns: 1; max-width: 18rem; }
  }
  .wu-home .wu-gallery.is-masonry {
    display: block;
    position: relative;
  }
  .wu-home .wu-gallery.is-masonry > figure {
    position: absolute;
    margin: 0;
  }
</style>
<div class="wu-home">
  <div class="wu-center wu-welcome">
    <h1>Welcome to the Wu Lab<br>at Scripps Research</h1>
    <p>{{ home.sections[1].text | escape }}</p>
  </div>
<div class="wu-center">
    <h2>About Us</h2>
    <p>{{ home.sections[3].text | escape }}</p>
    <a class="wu-button" href="{{ '/team/' | relative_url }}">Learn More</a>
  </div>
<div class="wu-center">
    <h2>Our Research Focus</h2>
    <p>{{ home.sections[5].text | escape }}</p>
    <a class="wu-button" href="{{ '/research/' | relative_url }}">Read More</a>
  </div>
<div class="wu-news">
    <h2>Latest News &amp; Events</h2>
    <div class="wu-gallery">
      {% for item in home.news_gallery %}
        {% assign photo = item.uri | prepend: "/wix-home/" %}
        {% assign photo_file = site.static_files | where: "path", photo | first %}
        <figure>
          {% if photo_file %}
            <img src="{{ photo | relative_url }}" alt="{{ item.alt | default: item.title | escape }}" loading="lazy">
          {% endif %}
          <figcaption>
            <h3>{{ item.title | escape }}</h3>
            {% if item.description != blank %}
              <p>{{ item.description | escape }}</p>
            {% endif %}
          </figcaption>
        </figure>
      {% endfor %}
    </div>
  </div>
</div>

<script>
(() => {
  const gallery = document.querySelector(".wu-home .wu-gallery");
  if (!gallery) return;

  const cards = Array.from(gallery.querySelectorAll(":scope > figure"));
  if (!cards.length) return;

  let frame;
  function scheduleLayout() {
    cancelAnimationFrame(frame);
    frame = requestAnimationFrame(layout);
  }

  function layout() {
    const style = getComputedStyle(gallery);
    const columns = Number(style.getPropertyValue("--news-columns"));
    const gap = parseFloat(style.columnGap);
    const width = (gallery.clientWidth - gap * (columns - 1)) / columns;
    if (!(width > 0)) return;

    gallery.classList.add("is-masonry");
    for (const card of cards) card.style.width = width + "px";

    const heights = Array(columns).fill(0);
    for (const card of cards) {
      const column = heights.indexOf(Math.min(...heights));
      card.style.left = column * (width + gap) + "px";
      card.style.top = heights[column] + "px";
      heights[column] += card.getBoundingClientRect().height + gap;
    }
    gallery.style.height = Math.max(...heights) - gap + "px";
  }

  if ("ResizeObserver" in window) {
    const observer = new ResizeObserver(scheduleLayout);
    for (const card of cards) observer.observe(card);
  }

  window.addEventListener("resize", scheduleLayout);
  window.addEventListener("load", scheduleLayout);
  scheduleLayout();
})();
</script>
