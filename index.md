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
          <stop offset="0%" stop-color="#4e4c49"/>
          <stop offset="55%" stop-color="#1d1c1a"/>
          <stop offset="100%" stop-color="#0d0c0b"/>
        </radialGradient>
        <radialGradient id="wStone" cx="32%" cy="28%" r="68%">
          <stop offset="0%" stop-color="#fffdf9"/>
          <stop offset="68%" stop-color="#f0eadf"/>
          <stop offset="100%" stop-color="#d7cebe"/>
        </radialGradient>
        <filter id="stShadow" x="-25%" y="-25%" width="160%" height="160%">
          <feDropShadow dx="2" dy="5" stdDeviation="4" flood-color="#2b1906" flood-opacity="0.30"/>
        </filter>
      </defs>
      <!-- Subtle Kaya wood grain -->
      <g stroke="#7a4c1b" stroke-opacity="0.11" stroke-width="1.3" fill="none">
        <path d="M0 24 Q 55 20 110 26 T 160 23"/>
        <path d="M0 58 Q 60 63 115 56 T 160 60"/>
        <path d="M0 96 Q 50 92 108 98 T 160 95"/>
        <path d="M0 132 Q 65 136 120 130 T 160 133"/>
      </g>
      <!-- Crisp 2x2 goban intersections -->
      <g stroke="#2c1d0f" stroke-opacity="0.72" stroke-width="1.8">
        <line x1="14" y1="54" x2="146" y2="54"/>
        <line x1="14" y1="106" x2="146" y2="106"/>
        <line x1="54" y1="14" x2="54" y2="146"/>
        <line x1="106" y1="14" x2="106" y2="146"/>
      </g>
      <!-- Vermilion vital point dot -->
      <circle cx="54" cy="54" r="11" fill="#bd3b2e" fill-opacity="0.22"/>
      <circle cx="54" cy="54" r="6.5" fill="#bd3b2e"/>
      <!-- Living black stone (lower-left) -->
      <g filter="url(#stShadow)">
        <circle cx="54" cy="106" r="22" fill="url(#bStone)"/>
        <ellipse cx="45" cy="96" rx="5.5" ry="3" transform="rotate(-28 45 96)" fill="#ffffff" fill-opacity="0.20"/>
        <ellipse cx="52" cy="104" rx="2.3" ry="3.4" fill="#f7f4ec"/>
        <ellipse cx="61" cy="102" rx="2.3" ry="3.4" fill="#f7f4ec"/>
      </g>
      <!-- Living white stone (upper-right) -->
      <g filter="url(#stShadow)">
        <circle cx="106" cy="54" r="22" fill="url(#wStone)" stroke="#33291e" stroke-opacity="0.16" stroke-width="0.9"/>
        <ellipse cx="97" cy="44" rx="6" ry="3.2" transform="rotate(-28 97 44)" fill="#ffffff" fill-opacity="0.72"/>
        <ellipse cx="99" cy="56" rx="2.3" ry="3.4" fill="#231f1b"/>
        <ellipse cx="108" cy="54" rx="2.3" ry="3.4" fill="#231f1b"/>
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
