---
layout: default_modified
title: PDF Viewer
permalink: /pdf.html
description: Read a PDF from this site without leaving it.
sitemap: false
---

# <span id="pdf-title">Document</span>

{::nomarkdown}
<p class="pdf-actions">
  <a class="btn" id="pdf-back" href="{{ '/publications.html' | relative_url }}">← Back</a>
  <a class="btn" id="pdf-download" href="#" download hidden>Download PDF</a>
</p>

<object id="pdf-object" type="application/pdf" style="width:100%;height:85vh;min-height:600px;border:1px solid #dbe8e8;border-radius:6px;" hidden>
  <p>Your browser can't display the PDF inline. <a id="pdf-fallback" href="#">Open it directly</a>.</p>
</object>

<p id="pdf-error" hidden>No PDF was specified. Go back to <a href="{{ '/publications.html' | relative_url }}">Publications</a> or <a href="{{ '/research.html' | relative_url }}">Research</a> and choose one.</p>

<script>
(function () {
  var base = "{{ '/' | relative_url }}";
  var name = new URLSearchParams(location.search).get('f') || '';
  // Only plain file names ending in .pdf from this site are allowed.
  var ok = /^[A-Za-z0-9_.\- ]+\.pdf$/i.test(name) && name.indexOf('..') === -1;
  if (!ok) { document.getElementById('pdf-error').hidden = false; return; }

  var url = base + encodeURIComponent(name);
  var obj = document.getElementById('pdf-object');
  obj.setAttribute('data', url + '#view=FitH');
  obj.hidden = false;

  var dl = document.getElementById('pdf-download');
  dl.href = url; dl.hidden = false;
  document.getElementById('pdf-fallback').href = url;

  // Titles come from _data/publications.yaml (pdf_title if set, otherwise title).
  var titles = {
{%- for p in site.data.publications -%}
{%- if p.pdf != blank -%}
{%- assign shown = p.pdf_title | default: p.title %}
    {{ p.pdf | remove_first: '/' | jsonify }}: {{ shown | jsonify }},
{%- endif -%}
{%- endfor %}
    {{ 'cv.pdf' | jsonify }}: "Curriculum Vitae"
  };
  var label = titles[name] || name.replace(/\.pdf$/i, '').replace(/[_]+/g, ' ');
  document.getElementById('pdf-title').textContent = label;
  document.title = label + ' | PDF';

  // "Back" returns to whichever page you came from.
  var back = document.getElementById('pdf-back');
  back.addEventListener('click', function (e) {
    if (document.referrer && document.referrer.indexOf(location.origin) === 0 && history.length > 1) {
      e.preventDefault(); history.back();
    }
  });
})();
</script>
<noscript><p>Please enable JavaScript to view PDFs here, or open the file from the Publications or Research page.</p></noscript>
{:/nomarkdown}
