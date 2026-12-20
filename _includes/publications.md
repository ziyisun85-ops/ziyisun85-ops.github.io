<h2 id="publications" style="margin: 2px 0px 0;">Publications</h2>

<style>
.publications .publication-filters {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  width: 100%;
  max-width: 340px;
  margin: 9px 0 20px;
  border-bottom: 1px solid rgba(117, 132, 147, 0.34);
}

/* Keep the headings available to assistive technology without repeating labels. */
.publications .publication-filters:not([hidden]) ~ .publication-panel .publication-category {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.publications .publication-filters[hidden],
.publications .publication-panel[hidden] {
  display: none;
}

.publications .publication-filter {
  min-width: 0;
  min-height: 44px;
  padding: 0 3px;
  border: 0;
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  background: transparent;
  color: inherit;
  opacity: 0.76;
  font: inherit;
  font-size: clamp(12px, 3.3vw, 14px);
  font-weight: 600;
  line-height: 1.2;
  text-align: center;
  white-space: nowrap;
  cursor: pointer;
}

.publications .publication-filter[aria-pressed="true"] {
  color: #23598f;
  border-bottom-color: currentColor;
  opacity: 1;
}

@media (hover: hover) {
  .publications .publication-filter:hover {
    opacity: 1;
  }
}

.publications .publication-filter:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: -4px;
  opacity: 1;
}

{% if site.auto_dark_mode %}
@media (prefers-color-scheme: dark) {
  .publications .publication-filter[aria-pressed="true"] {
    color: #93c8ff;
  }
}
{% endif %}

.publications .publication-category {
  margin: 18px 0 8px;
}

.publications ol.bibliography {
  margin-top: 0;
}

@media screen and (max-width: 600px) {
  .publications ol.bibliography li .pub-row--contained-teaser {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
    margin-inline: 15px;
  }

  .publications ol.bibliography li .pub-row--contained-teaser > .abbr,
  .publications ol.bibliography li .pub-row--contained-teaser > .col-sm-9 {
    box-sizing: border-box;
    width: 100%;
    min-width: 0;
    padding-inline: 0 !important;
  }

  .publications ol.bibliography li .pub-row--contained-teaser > .abbr {
    height: auto;
    margin: 0;
  }

  .publications ol.bibliography li .pub-row--contained-teaser .abbr .badge {
    display: none; /* The review status is already shown below the authors. */
  }

  .publications ol.bibliography li .pub-row--contained-teaser .teaser {
    display: block;
    width: 100%;
    height: auto;
    margin: 0;
    box-shadow: none;
  }
}
</style>

<div class="publications">
<div class="publication-filters" role="group" aria-label="Filter publications by topic" hidden>
{% for category in site.data.publications.categories %}
{% assign matching_papers = site.data.publications.main | where: "category", category.id %}
{% if matching_papers.size > 0 %}
<button type="button" class="publication-filter" aria-pressed="false" aria-controls="publication-panel-{{ category.id }}" title="{{ category.name | escape }}">{{ category.label | default: category.name | escape }}</button>
{% endif %}
{% endfor %}
</div>
{% for category in site.data.publications.categories %}
{% assign papers = site.data.publications.main | where: "category", category.id %}
{% if papers.size > 0 %}
<section class="publication-panel" id="publication-panel-{{ category.id }}" aria-labelledby="publications-{{ category.id }}">
<h3 id="publications-{{ category.id }}" class="publication-category">{{ category.name | escape }}</h3>
<ol class="bibliography" aria-labelledby="publications-{{ category.id }}">

{% for link in papers %}

<li>
<div class="pub-row{% if link.image_contain %} pub-row--contained-teaser{% endif %}">
  {% if link.image or link.video or link.conference_short %}
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.video %}
    <div class="teaser-video">
      <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="">
      <div class="teaser-video-clip{% if link.video_crop_top %} crop-top{% endif %}">
        <video src="{{ link.video }}" poster="{{ link.image }}" autoplay muted loop playsinline preload="metadata" aria-label="{{ link.title | escape }}"></video>
      </div>
    </div>
    {% elsif link.image %}
    {% if link.image_contain %}
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="{{ link.image_alt | escape }}" style="height:auto;max-width:100%;object-fit:contain">
    {% else %}
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width=100;height=40%">
    {% endif %}
    {% endif %}
    {% if link.conference_short %}
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
  </div>
  {% endif %}
  <div class="{% if link.image or link.video or link.conference_short %}col-sm-9{% else %}col-sm-12{% endif %}" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title">
        {% if link.paper %}
        <a href="{{ link.paper }}" target="_blank" rel="noopener">{{ link.title }}</a>
        {% elsif link.pdf %}
        <a href="{{ link.pdf }}">{{ link.title }}</a>
        {% elsif link.arxiv %}
        <a href="{{ link.arxiv }}" target="_blank" rel="noopener">{{ link.title }}</a>
        {% else %}
        {{ link.title }}
        {% endif %}
      </div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    {% if link.description %}<div class="manuscript-description">{{ link.description | escape }}</div>{% endif %}
    <div class="links">
      {% if link.paper %}
      <a href="{{ link.paper }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">Paper</a>
      {% endif %}
      {% if link.pdf %}
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.arxiv %}
      <a href="{{ link.arxiv }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener" style="font-size:12px;">arXiv</a>
      {% endif %}
      {% if link.code %}
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.page %}
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.project %}
      <a href="{{ link.project }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project</a>
      {% endif %}
      {% if link.notes %}
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %}
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<br>

{% endfor %}

</ol>
</section>
{% endif %}
{% endfor %}
<script>
(() => {
  const root = document.currentScript.parentElement;
  const filters = root.querySelector('.publication-filters');
  const buttons = [...filters.querySelectorAll('button')];
  const entries = buttons.map(button => ({
    button,
    panel: document.getElementById(button.getAttribute('aria-controls'))
  }));
  if (entries.length < 2 || entries.some(({panel}) => !panel)) return;

  function select(activeButton) {
    entries.forEach(({button, panel}) => {
      const selected = button === activeButton;
      button.setAttribute('aria-pressed', String(selected));
      panel.hidden = !selected;
      panel.querySelectorAll('video[autoplay]').forEach(video => {
        if (selected) {
          const playback = video.play();
          if (playback) playback.catch(() => {});
        } else {
          video.pause();
        }
      });
    });
  }

  function linkedButton() {
    const target = document.getElementById(window.location.hash.slice(1));
    return entries.find(({panel}) => target && panel.contains(target))?.button;
  }

  buttons.forEach(button => button.addEventListener('click', () => select(button)));
  window.addEventListener('hashchange', () => {
    const linked = linkedButton();
    if (linked) select(linked);
  });
  select(linkedButton() || buttons[0]);
  filters.hidden = false;
})();
</script>
</div>

<h3 style="margin: 18px 0 8px;">Patents and Software</h3>

<ul style="margin-top: 0;">
  <li><strong>Invention Patent:</strong> A High-Stability PTO System for Duck-Type Wave Energy Converters. <em>First student inventor.</em></li>
  <li><strong>Software Copyright:</strong> Underwater Polarized Light Field Prediction Software for Biomimetic Navigation V1.0 (Registration No. 2024SR0140235).</li>
</ul>
