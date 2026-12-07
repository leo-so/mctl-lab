---
layout: page
permalink: /people/
title: people
description: Members of the Music and Culture Technology Lab.
nav: true
nav_order: 7
_styles: >
  .people-group { margin-top: 2.5rem; }
  .people-group h2 { font-size: 1.5rem; border-bottom: 1px solid var(--global-divider-color); padding-bottom: 0.4rem; margin-bottom: 1.25rem; }
  .people-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 1.75rem 1.25rem; }
  .people-grid.lead { grid-template-columns: 1fr; }
  .person { text-align: center; }
  .person .avatar { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; margin: 0 auto 0.6rem; display: flex; align-items: center; justify-content: center; }
  .person .avatar.initials { background: color-mix(in srgb, var(--global-theme-color) 14%, transparent); color: var(--global-theme-color); font-size: 2.1rem; font-weight: 300; letter-spacing: 0.05em; }
  .person .name { font-weight: 500; font-size: 1.05rem; color: var(--global-text-color); }
  .person .role { font-size: 0.85rem; color: var(--global-text-color-light); margin-top: 0.15rem; }
  .person .bio { font-size: 0.85rem; color: var(--global-text-color); margin-top: 0.35rem; }
  .person .links { margin-top: 0.35rem; font-size: 1.05rem; }
  .person .links a { color: var(--global-theme-color); margin: 0 0.3rem; }
  .people-grid.lead .person { display: flex; gap: 1.75rem; align-items: center; text-align: left; }
  .people-grid.lead .person .avatar { width: 180px; height: 180px; margin: 0; flex-shrink: 0; }
  .people-grid.lead .person .name { font-size: 1.3rem; }
  .people-grid.lead .person .role, .people-grid.lead .person .bio { font-size: 0.95rem; }
  @media (max-width: 576px) { .people-grid.lead .person { flex-direction: column; text-align: center; } .people-grid.lead .person .avatar { margin: 0 auto; } }
---

<!-- Members are listed in _data/members.yml; edit that file to add, remove or move people. -->

<div class="people">
{%- for group in site.data.members -%}
<section class="people-group">
<h2>{{ group.group }}</h2>
<div class="people-grid{% if forloop.first %} lead{% endif %}">
{%- for m in group.members -%}
<div class="person">
{%- if m.photo -%}
<img class="avatar" src="{{ m.photo | prepend: '/assets/img/' | relative_url }}" alt="{{ m.name }}" loading="lazy">
{%- else -%}
{%- assign words = m.name | split: ' ' -%}
<div class="avatar initials" aria-hidden="true">{{ words.first | slice: 0 }}{{ words.last | slice: 0 }}</div>
{%- endif -%}
<div class="info">
<div class="name">{{ m.name }}</div>
{%- if m.role -%}<div class="role">{{ m.role }}</div>{%- endif -%}
{%- if m.bio -%}<div class="bio">{{ m.bio }}</div>{%- endif -%}
{%- if m.email or m.website -%}
<div class="links">
{%- if m.email -%}<a href="mailto:{{ m.email }}" title="Email {{ m.name }}"><i class="fa-solid fa-envelope"></i></a>{%- endif -%}
{%- if m.website -%}<a href="{{ m.website }}" title="{{ m.name }}'s website"><i class="fa-solid fa-globe"></i></a>{%- endif -%}
</div>
{%- endif -%}
</div>
</div>
{%- endfor -%}
</div>
</section>
{%- endfor -%}
</div>
