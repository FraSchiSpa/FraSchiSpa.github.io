---
title: Photography
description: Photography by Francesco Schirripa Spagnolo and courses with Photo Experience, Pisa.
---
Beyond statistics, I am passionate about photography. I teach in the photography courses run in Pisa by [Photo Experience](https://www.photoexperiencepisa.it/), a local photography association.
{: .lead}

<section class="course" data-until="2027-02-16">
<h2>Next course: basic and digital photography</h2>
<p>Pisa, 12 January to 16 February 2027. Six evening classes on composition, exposure and light, plus two photo walks. In Italian.</p>
<p><a href="https://www.corsifotografiapisa.it/2026/11/18/corso-base-fotografia-ed-elaborazione-digitale-pisa-gennaio-2027/">Programme and enrolment</a></p>
</section>
<script>
// The course box hides itself after its end date.
document.querySelectorAll('[data-until]').forEach(e => { e.hidden = new Date() > new Date(e.dataset.until + 'T23:59'); });
</script>

{% assign shots = site.static_files | where_exp: "f", "f.path contains '/assets/photography/'" | sort: "name" %}{% if shots.size > 0 %}<h2>A selection of my photographs</h2>
<div class="gallery">
{% for f in shots %}{% assign p = site.data.photos[f.name] %}<figure{% if p.ratio %} style="--r:{{ p.ratio }}"{% endif %}><img src="{{ f.path | relative_url }}" alt="{% if p.caption %}{{ p.caption | escape }}{% else %}Photograph {{ forloop.index }} by {{ site.title }}{% endif %}"{% if p.ratio %} loading="lazy"{% endif %}>{% if p.caption %}<figcaption>{{ p.caption }}</figcaption>{% endif %}</figure>
{% endfor %}</div>
{% if site.instagram %}<p class="more">More photographs on <a href="https://www.instagram.com/{{ site.instagram }}/">Instagram</a>.</p>{% endif %}
<script>
// Pictures without a ratio in _data/photos.yml: read it from the file.
document.querySelectorAll('.gallery figure:not([style]) img').forEach(i => {
  const set = () => i.parentNode.style.setProperty('--r', i.naturalWidth / i.naturalHeight);
  i.complete && i.naturalWidth ? set() : i.addEventListener('load', set);
});
</script>{% endif %}
