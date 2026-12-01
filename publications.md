---
layout: default_modified
title: Publications | Nidheesh Virakante
description: Journal Articles and Conference Proceedings
permalink: /publications.html
---

# Publications

Also listed on
{% if site.scholar_id %}<a href="https://scholar.google.com/citations?user={{ site.scholar_id }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>{% endif %}{% if site.scholar_id and site.orcid_id %} and {% endif %}{% if site.orcid_id %}<a href="https://orcid.org/{{ site.orcid_id }}" target="_blank" rel="noopener noreferrer">ORCID</a>{% endif %}.

{% assign sections = "journal|Journal Articles,conference|Conference Proceedings,preparation|Under Review / In Preparation" | split: "," %}
{% for s in sections %}
{% assign parts = s | split: "|" %}
{% assign items = site.data.publications | where: "type", parts[0] %}
{% if items.size > 0 %}

## {{ parts[1] }}

<ol class="pub-list"{% if parts[0] != "preparation" %} reversed{% endif %}>
{% for p in items %}
  <li>
    <span class="pub-title">{{ p.title }}</span>
    {% if p.authors != blank %}<br><span class="pub-authors">{{ p.authors | replace: "N. Virakante", "<strong>N. Virakante</strong>" }}</span>{% endif %}
    {% if p.venue != blank or p.year %}<br><em>{{ p.venue }}</em>{% if p.venue != blank and p.year %}, {% endif %}{{ p.year }}{% endif %}
    {% if p.note != blank %}<span class="pub-tag">{{ p.note }}</span>{% endif %}
    {% if p.status != blank %}<span class="pub-tag">{{ p.status }}</span>{% endif %}
    {% if p.doi != blank or p.arxiv != blank or p.pdf != blank %}
    <br><span class="pub-links">
      {% if p.doi != blank %}<a href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener noreferrer" aria-label="DOI for {{ p.title | strip_html | escape }}">DOI</a>{% endif %}
      {% if p.arxiv != blank %}<a href="https://arxiv.org/abs/{{ p.arxiv }}" target="_blank" rel="noopener noreferrer" aria-label="arXiv page for {{ p.title | strip_html | escape }}">arXiv</a>{% endif %}
      {% if p.pdf != blank %}<a href="{{ p.pdf | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="PDF of {{ p.title | strip_html | escape }}">PDF</a>{% endif %}
    </span>
    {% endif %}
  </li>
{% endfor %}
</ol>

{% endif %}
{% endfor %}
