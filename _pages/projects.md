---
layout: page
title: projects
permalink: /projects/
description: Research projects of the Music and Culture Technology Lab.
nav: true
nav_order: 3
_styles: >
  .research-project { margin-top: 2.5rem; }
  .research-project + .research-project { border-top: 1px solid var(--global-divider-color); padding-top: 2.5rem; }
  .research-project h2 { font-size: 1.5rem; margin-bottom: 1rem; }
  .research-project .figure { float: right; width: 48%; margin: 0.25rem 0 1rem 1.5rem; }
  .research-project:nth-of-type(even) .figure { float: left; margin: 0.25rem 1.5rem 1rem 0; }
  .research-project .figure img { width: 100%; height: auto; border-radius: 4px; }
  .research-project h3 { font-size: 1.05rem; font-weight: 500; margin: 1.25rem 0 0.5rem; clear: both; }
  .research-project .ref { display: flex; gap: 0.5rem; }
  .research-project .ref-num { flex: 0 0 2.2rem; padding-top: 1rem; color: var(--global-text-color-light); }
  .research-project .ref .publications { flex: 1 1 auto; min-width: 0; width: 100%; margin: 0; }
  .research-project .ref .publications .author > em { border-bottom: none; }
  .research-project .ref ol.bibliography { margin-bottom: 0; }
  .research-project .extra-links a { margin-right: 0.4rem; }
  @media (max-width: 576px) { .research-project .figure, .research-project:nth-of-type(even) .figure { float: none; width: 100%; margin: 0 0 1rem; } }
---

<!-- Projects are listed in _data/research.yml; edit that file to add or change projects. -->

<div class="research">
{%- for project in site.data.research -%}
<section class="research-project">
<h2>{{ project.title }}</h2>
{%- if project.image -%}
<div class="figure"><img src="{{ project.image | prepend: '/assets/img/' | relative_url }}" alt="{{ project.image_alt | default: project.title }}" loading="lazy"></div>
{%- endif -%}
<div class="description">{{ project.description | markdownify }}</div>
{%- if project.links -%}
<div class="extra-links links">
{%- for link in project.links -%}
<a href="{{ link.url }}" class="btn btn-sm z-depth-0" role="button">{{ link.label }}</a>
{%- endfor -%}
</div>
{%- endif -%}
{%- if project.references -%}
<h3>References</h3>
{%- for key in project.references -%}
<div class="ref">
<div class="ref-num">[{{ forloop.index }}]</div>
<div class="publications">{% bibliography --group_by none --query @*[key={{key}}] %}</div>
</div>
{%- endfor -%}
{%- endif -%}
</section>
{%- endfor -%}
</div>
