---
layout: default_modified
title: Publications | Nidheesh Virakante
description: Journal Articles and Conference Proceedings
permalink: /publications.html
---


# Publications

<p class="pub-intro">Also listed on {% if site.scholar_id %}<a href="https://scholar.google.com/citations?user={{ site.scholar_id }}" target="_blank" rel="noopener noreferrer">Google Scholar</a>{% endif %}{% if site.scholar_id and site.orcid_id %} and {% endif %}{% if site.orcid_id %}<a href="https://orcid.org/{{ site.orcid_id }}" target="_blank" rel="noopener noreferrer">ORCID</a>{% endif %}.</p>

{%- assign sections = "journal|Journal Articles,conference|Conference Proceedings,preparation|In Preparation" | split: "," -%}
{%- for s in sections -%}
{%- assign parts = s | split: "|" -%}
{%- assign items = site.data.publications | where: "type", parts[0] -%}
{%- if items.size > 0 -%}
<h2 class="pub-heading">{{ parts[1] }}</h2>
{%- for p in items -%}
{%- assign main = "" -%}
{%- if p.doi != blank -%}{%- capture main -%}https://doi.org/{{ p.doi }}{%- endcapture -%}
{%- elsif p.arxiv != blank -%}{%- capture main -%}https://arxiv.org/abs/{{ p.arxiv }}{%- endcapture -%}
{%- elsif p.pdf != blank -%}{%- capture main -%}{{ '/pdf.html' | relative_url }}?f={{ p.pdf | remove_first: '/' | url_encode }}{%- endcapture -%}
{%- endif -%}
<article class="pub-item"><span class="pub-num">{{ forloop.rindex }}.</span><div class="pub-body">
<h3 class="pub-title">{%- if main != "" -%}<a href="{{ main }}" target="_blank" rel="noopener noreferrer">{{ p.title }}</a>{%- else -%}{{ p.title }}{%- endif -%}</h3>
{%- if p.authors != blank -%}<p class="pub-authors">{{ p.authors | replace: "N. Virakante", "<strong>N. Virakante</strong>" }}</p>{%- endif -%}
{%- if p.venue != blank or p.year or p.note != blank or p.status != blank -%}
<p class="pub-venue">{%- if p.venue != blank -%}<em>{{ p.venue }}</em>{%- endif -%}{%- if p.venue != blank and p.year -%}, {%- endif -%}{{ p.year }}{%- if p.note != blank -%}<span class="pub-tag">{{ p.note }}</span>{%- endif -%}{%- if p.status != blank -%}<span class="pub-tag">{{ p.status }}</span>{%- endif -%}</p>
{%- endif -%}
{%- if p.doi != blank or p.arxiv != blank or p.pdf != blank -%}
<p class="pub-links">
{%- if p.doi != blank -%}<a href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener noreferrer" aria-label="DOI for {{ p.title | strip_html | escape }}">DOI</a>{%- endif -%}
{%- if p.arxiv != blank -%}<a href="https://arxiv.org/abs/{{ p.arxiv }}" target="_blank" rel="noopener noreferrer" aria-label="arXiv page for {{ p.title | strip_html | escape }}">arXiv</a>{%- endif -%}
{%- if p.pdf != blank -%}<a href="{{ '/pdf.html' | relative_url }}?f={{ p.pdf | remove_first: '/' | url_encode }}" aria-label="PDF of {{ p.title | strip_html | escape }}">PDF</a>{%- endif -%}
</p>
{%- endif -%}
</div></article>
{%- endfor -%}
{%- endif -%}
{%- endfor -%}
