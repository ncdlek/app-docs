---
title: "Apps by Engin Yazılan — Capture GO, Game Clock Pro and YOMI"
description: "Small, careful iPhone and iPad apps for Go and board game players by independent developer Engin Yazılan: Capture GO, Game Clock Pro, and YOMI (coming soon)."
kind: site
---

<section class="studio-hero">
  <div class="studio-hero-copy">
    <p class="eyebrow">Independent Go Craft · iPhone &amp; iPad</p>
    <h1>Small, careful apps for people who love Go.</h1>
    <p>Built by one independent developer who plays Go — quiet tools for learning the game, timing a match across the board, and sharpening your reading.</p>
  </div>
  <div class="studio-emblem" aria-hidden="true">
    <svg class="goban-emblem" viewBox="0 0 160 160" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <radialGradient id="bStone" cx="34%" cy="30%" r="65%">
          <stop offset="0%" stop-color="#504e4a"/>
          <stop offset="55%" stop-color="#1d1c1a"/>
          <stop offset="100%" stop-color="#0d0c0b"/>
        </radialGradient>
        <radialGradient id="wStone" cx="32%" cy="28%" r="68%">
          <stop offset="0%" stop-color="#fffdf9"/>
          <stop offset="68%" stop-color="#f0eadf"/>
          <stop offset="100%" stop-color="#d7cebe"/>
        </radialGradient>
        <linearGradient id="gokeWood" x1="15%" y1="0%" x2="85%" y2="100%">
          <stop offset="0%" stop-color="#c97d3c"/>
          <stop offset="52%" stop-color="#944e21"/>
          <stop offset="100%" stop-color="#653112"/>
        </linearGradient>
        <filter id="stShadow" x="-25%" y="-25%" width="160%" height="160%">
          <feDropShadow dx="1.5" dy="4" stdDeviation="3.5" flood-color="#2b1906" flood-opacity="0.28"/>
        </filter>
      </defs>
      <!-- Subtle Kaya wood grain -->
      <g stroke="#7a4c1b" stroke-opacity="0.11" stroke-width="1.3" fill="none">
        <path d="M0 24 Q 55 20 110 26 T 160 23"/>
        <path d="M0 64 Q 60 69 115 62 T 160 66"/>
        <path d="M0 104 Q 50 100 108 106 T 160 103"/>
        <path d="M0 138 Q 65 142 120 136 T 160 139"/>
      </g>
      <!-- Crisp 3x3 miniature goban lines -->
      <g stroke="#2c1d0f" stroke-opacity="0.52" stroke-width="1.4">
        <line x1="14" y1="38" x2="146" y2="38"/>
        <line x1="14" y1="80" x2="146" y2="80"/>
        <line x1="14" y1="122" x2="146" y2="122"/>
        <line x1="38" y1="14" x2="38" y2="146"/>
        <line x1="80" y1="14" x2="80" y2="146"/>
        <line x1="122" y1="14" x2="122" y2="146"/>
      </g>
      <!-- Center hoshi -->
      <circle cx="80" cy="80" r="3" fill="#2c1d0f" fill-opacity="0.7"/>
      <!-- Carved wooden Go-ke bowl overflowing with 3 living Go stones (Capture GO, Clock, YOMI) -->
      <g filter="url(#stShadow)">
        <!-- Peeking stones -->
        <circle cx="62" cy="64" r="19" fill="url(#bStone)"/>
        <ellipse cx="55" cy="56" rx="4.5" ry="2.4" transform="rotate(-28 55 56)" fill="#fff" fill-opacity="0.22"/>
        <ellipse cx="58" cy="63" rx="1.9" ry="2.8" fill="#f7f4ec"/>
        <ellipse cx="66" cy="63" rx="1.9" ry="2.8" fill="#f7f4ec"/>

        <circle cx="99" cy="62" r="18.5" fill="url(#wStone)" stroke="#33291e" stroke-opacity="0.16" stroke-width="0.8"/>
        <ellipse cx="92" cy="54" rx="5" ry="2.6" transform="rotate(-28 92 54)" fill="#fff" fill-opacity="0.72"/>
        <ellipse cx="95" cy="62" rx="1.9" ry="2.8" fill="#231f1b"/>
        <ellipse cx="103" cy="62" rx="1.9" ry="2.8" fill="#231f1b"/>

        <circle cx="80" cy="70" r="17.5" fill="url(#bStone)"/>
        <ellipse cx="74" cy="63" rx="4.2" ry="2.2" transform="rotate(-28 74 63)" fill="#fff" fill-opacity="0.22"/>
        <ellipse cx="77" cy="70" rx="1.8" ry="2.6" fill="#f7f4ec"/>
        <ellipse cx="84" cy="70" rx="1.8" ry="2.6" fill="#f7f4ec"/>

        <!-- Carved wooden Go-ke bowl belly -->
        <path d="M32 78 C20 106 32 132 52 135 Q80 141 108 135 C128 132 140 106 128 78 Q80 89 32 78 Z" fill="url(#gokeWood)"/>
        <path d="M44 95 Q62 103 78 104" stroke="#ffdfb0" stroke-opacity="0.34" stroke-width="4.5" stroke-linecap="round" fill="none"/>
        <path d="M33 78 Q80 89 127 78" stroke="#f6c788" stroke-opacity="0.46" stroke-width="2" stroke-linecap="round" fill="none"/>
      </g>
    </svg>
  </div>
</section>

<div class="apps">
{%- for entry in site.data.apps %}
{%- assign app = entry[1] %}
  <a class="app-card" style="--card-accent: {{ app.accent }}" href="{{ '/' | append: entry[0] | append: '/' | relative_url }}">
    <div class="app-card-top">
      <img src="{{ app.icon | relative_url }}" alt="{{ app.name }} icon" width="68" height="68">
      {%- if app.status_badge %}
      <span class="status-pill">{{ app.status_badge }}</span>
      {%- endif %}
    </div>
    <div class="app-card-body">
      <h2>{{ app.name }}</h2>
      <p class="app-tagline">{{ app.tagline }}</p>
    </div>
    <div class="app-card-foot">
      <span>{{ app.price_label }}</span>
      <span class="app-card-arrow" aria-hidden="true">→</span>
    </div>
  </a>
{%- endfor %}
</div>

<div class="hub-note">
  <span class="hanko hanko--sm" aria-hidden="true">読</span>
  <p>Every app has an overview, a support page with answers to common questions, a privacy policy and terms. For a plain-text summary of all apps, see <a href="{{ '/llms.txt' | relative_url }}">llms.txt</a>.</p>
</div>
