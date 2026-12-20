<h2 id="publications" style="margin: 2px 0px 0;">Publications</h2>

<style>
.publications .publication-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
  margin: 14px 0 20px;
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
  --topic-accent: #245aaa;
  --topic-start: #204779;
  --topic-end: #275f9c;
  --topic-rgb: 58, 113, 187;
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  gap: 8px;
  box-sizing: border-box;
  max-width: 100%;
  min-height: 44px;
  padding: 6px 13px 6px 7px;
  border: 1px solid rgba(var(--topic-rgb), 0.27);
  border-radius: 12px;
  background: rgba(var(--topic-rgb), 0.075);
  color: inherit;
  box-shadow: 0 1px 3px rgba(25, 42, 65, 0.07);
  font: inherit;
  font-size: 0.875em;
  font-weight: 600;
  line-height: 1.25;
  text-align: left;
  cursor: pointer;
  transition: background-color 160ms ease, box-shadow 160ms ease, transform 160ms ease;
}

.publications .publication-filter--underwater {
  --topic-accent: #176959;
  --topic-start: #0f524b;
  --topic-end: #146e60;
  --topic-rgb: 29, 138, 116;
}

.publications .publication-filter--engineering-ai {
  --topic-accent: #6846a4;
  --topic-start: #513378;
  --topic-end: #6d4b99;
  --topic-rgb: 116, 82, 174;
}

.publications .publication-filter-icon {
  display: grid;
  place-items: center;
  flex: none;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  background: rgba(var(--topic-rgb), 0.14);
  color: var(--topic-accent);
}

.publications .publication-filter-icon svg {
  width: 16px;
  height: 16px;
}

.publications .publication-filter[aria-pressed="true"] {
  color: #fff;
  border-color: var(--topic-start);
  background: linear-gradient(115deg, var(--topic-start), var(--topic-end));
  box-shadow: 0 3px 9px rgba(var(--topic-rgb), 0.33);
}

.publications .publication-filter[aria-pressed="true"] .publication-filter-icon {
  color: #fff;
  background: rgba(255, 255, 255, 0.19);
}

@media (hover: hover) {
  .publications .publication-filter:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 10px rgba(var(--topic-rgb), 0.25);
  }

  .publications .publication-filter[aria-pressed="false"]:hover {
    background: rgba(var(--topic-rgb), 0.14);
  }
}

.publications .publication-filter:focus-visible {
  outline: 2px solid #5b96ce;
  outline-offset: 3px;
}

@media (prefers-color-scheme: dark) {
  .publications .publication-filter:not([aria-pressed="true"]) .publication-filter-icon {
    color: #91c5ff;
  }

  .publications .publication-filter--underwater:not([aria-pressed="true"]) .publication-filter-icon {
    color: #7cd8c5;
  }

  .publications .publication-filter--engineering-ai:not([aria-pressed="true"]) .publication-filter-icon {
    color: #d0b2ff;
  }
}

@media (prefers-reduced-motion: reduce) {
  .publications .publication-filter {
    transition: none;
  }

  .publications .publication-filter:hover {
    transform: none;
  }
}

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
<button type="button" class="publication-filter publication-filter--{{ category.id }}" aria-pressed="false" aria-controls="publication-panel-{{ category.id }}">
  <span class="publication-filter-icon" aria-hidden="true">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.65" stroke-linecap="round" stroke-linejoin="round" focusable="false">
      {% case category.id %}
      {% when "humanoid" %}
      <rect x="5" y="7" width="14" height="12" rx="3"/><path d="M12 4v3M3 12v3m18-3v3M9 12h.01M15 12h.01M10 16h4"/>
      {% when "underwater" %}
      <path d="M3 8c3 0 3-2 6-2s3 2 6 2 3-2 6-2M3 13c3 0 3-2 6-2s3 2 6 2 3-2 6-2M3 18c3 0 3-2 6-2s3 2 6 2 3-2 6-2"/>
      {% else %}
      <rect x="6" y="6" width="12" height="12" rx="2"/><rect x="9" y="9" width="6" height="6" rx="1"/><path d="M10 3v3m4-3v3m-4 12v3m4-3v3M3 10h3m-3 4h3m12-4h3m-3 4h3"/>
      {% endcase %}
    </svg>
  </span>
  <span>{{ category.name | escape }}</span>
</button>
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
