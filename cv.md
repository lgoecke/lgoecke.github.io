---
tab_title: "cv · luca göcke"
layout: single
title: "luca göcke"
description: "CV of Luca Göcke (Luca Goecke), physicist and musician: scientific projects, teaching, conferences, artistic projects, education, skills and passions."
permalink: /cv/
---

<style>
  /* Section Spacing */
  .cv-section {
    margin-top: 3rem;
    margin-bottom: 1rem;
  }

  /* Chic Lowercase Headers (Matches your album titles) */
  .cv-header {
    font-size: 0.9rem;
    font-weight: bold;
    letter-spacing: 0.15em;
    color: #999;
    text-transform: lowercase;
    margin-bottom: 2rem;
    border-bottom: 1px solid #e5e5e5;
    padding-bottom: 0.5rem;
  }

  /* Editorial Two-Column Grid */
  .cv-item {
    display: flex;
    flex-direction: row;
    align-items: baseline;
    margin-bottom: 1.5rem;
  }

  /* Monospace Dates (Matches your audio player) */
  .cv-dates {
    flex: 0 0 140px; /* Fixed width for the left column */
    font-family: monospace;
    font-size: 0.85rem;
    color: #999;
    letter-spacing: -0.02em;
  }

  /* Content Column */
  .cv-content {
    flex-grow: 1;
    max-width: 600px; /* Keeps line lengths comfortable for reading */
  }

  .cv-title {
    font-size: 1.05rem;
    font-weight: 500;
    color: #111;
    margin: 0 0 0.2rem 0;
  }

  .cv-institution {
    font-size: 0.9rem;
    color: #888;
    margin: 0 0 0.5rem 0;
  }

  .cv-desc {
    font-size: 0.85rem;
    line-height: 1.6;
    color: #666;
    margin: 0;
  }

  /* Skills Specific Formatting */
  .cv-skill-row {
    display: flex;
    margin-bottom: 0.8rem;
    font-size: 0.9rem;
  }

  .cv-skill-category {
    flex: 0 0 140px;
    color: #999;
    font-weight: 500;
  }

  .cv-skill-items {
    color: #111;
  }

  /* Mobile Responsiveness */
  @media (max-width: 600px) {
    .cv-item {
      flex-direction: column;
    }
    .cv-dates {
      margin-bottom: 0.3rem;
      flex: auto;
    }
    .cv-skill-row {
      flex-direction: column;
      margin-bottom: 1.2rem;
    }
    .cv-skill-category {
      margin-bottom: 0.2rem;
      flex: auto; /* 140px basis would become a 140px height in column layout */
    }

  }

  .cv-link {
    color: inherit;
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .cv-link:hover {
    color: #888;
  }

  .cv-link-arrow {
    font-family: monospace;
    font-size: 0.8rem;
    margin-left: 0.2rem;
    color: #bbb;
  }

  /* PDF download link, sitting on the right of the first section header */
  .cv-pdf {
    float: right;
    font-weight: 400;
    letter-spacing: 0.1em;
    color: #999 !important;
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .cv-pdf:hover {
    color: #111 !important;
  }

  .cv-bullets {
    font-size: 0.85rem;
    line-height: 1.6;
    color: #666;
    margin: 0;
    padding-left: 1.1rem;
  }
</style>

<div class="cv-section">
  <h2 class="cv-header">scientific projects<a href="/assets/luca-goecke-cv.pdf" download="luca-goecke-cv.pdf" class="cv-pdf">academic cv ↓</a></h2>
  {% for job in site.data.cv.scientific %}
    <div class="cv-item">
      <div class="cv-dates">{{ job.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=job.title url=job.url %}
        <p class="cv-institution">{{ job.institution }}</p>
        {% if job.description %}
          <p class="cv-desc">{{ job.description }}</p>
        {% endif %}
        {% if job.bullets %}
          <ul class="cv-bullets">
            {% for b in job.bullets %}<li>{{ b }}</li>{% endfor %}
          </ul>
        {% endif %}
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">teaching experience</h2>
  {% for role in site.data.cv.teaching %}
    <div class="cv-item">
      <div class="cv-dates">{{ role.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=role.title %}
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">conferences &amp; schools</h2>
  {% for event in site.data.cv.conferences %}
    <div class="cv-item">
      <div class="cv-dates">{{ event.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=event.title %}
        <p class="cv-institution">{{ event.institution }}</p>
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">psychoanalytic study</h2>
  {% for study in site.data.cv.psychoanalytic %}
    <div class="cv-item">
      <div class="cv-dates">{{ study.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=study.title %}
        <p class="cv-institution">{{ study.institution }}</p>
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">artistic projects</h2>
  {% for project in site.data.cv.artistic %}
    <div class="cv-item">
      <div class="cv-dates">{{ project.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=project.title url=project.url %}
        <p class="cv-institution">{{ project.institution }}</p>
        {% if project.description %}
          <p class="cv-desc">{{ project.description }}</p>
        {% endif %}
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">education</h2>
  {% for degree in site.data.cv.education %}
    <div class="cv-item">
      <div class="cv-dates">{{ degree.dates }}</div>
      <div class="cv-content">
        {% include cv-title.html title=degree.title url=degree.url %}
        <p class="cv-institution">{{ degree.institution }}</p>
        {% if degree.description %}
          <p class="cv-desc">{{ degree.description }}</p>
        {% endif %}
      </div>
    </div>
  {% endfor %}
</div>

<div class="cv-section">
  <h2 class="cv-header">skills &amp; passions</h2>
  {% for skill in site.data.cv.skills %}
    <div class="cv-skill-row">
      <div class="cv-skill-category">{{ skill.category }}</div>
      <div class="cv-skill-items">{{ skill.items }}</div>
    </div>
  {% endfor %}
</div>
