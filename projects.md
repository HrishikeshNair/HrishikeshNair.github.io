---
layout: default
title: Projects
permalink: /projects/
---

<h1 style="text-align: center;">Projects</h1>
<p class="subheading" style="text-align: center;">Things I've built.</p>

<!-- Search Bar -->
<div class="blog-search">
  <div class="search-wrapper full-width">
    <input type="text" id="searchInput" placeholder="Search tags or titles (e.g. travel, maps)">
    <button class="search-icon">
      <i class="fas fa-search"></i>
    </button>
  </div>
</div>

<!-- Project Grid -->
{% assign projects = site.projects | sort: 'date' | reverse %}
<ul class="project-grid">
  {% for project in projects %}
    {% comment %} The button only appears once the tool's files are in the repo (or the project points somewhere external). {% endcomment %}
    {% assign live_link = nil %}
    {% if project.external_url %}
      {% assign live_link = project.external_url %}
    {% elsif project.app %}
      {% assign app_file = project.app | append: 'index.html' %}
      {% assign app_found = site.static_files | where: "path", app_file | first %}
      {% if app_found %}{% assign live_link = project.app %}{% endif %}
    {% endif %}
    {% assign img_found = nil %}
    {% if project.image %}{% assign img_found = site.static_files | where: "path", project.image | first %}{% endif %}
    <li class="project-card" data-tags="{{ project.tags | join: ' ' }}">
      <a class="project-thumb" href="{{ project.url }}" aria-hidden="true" tabindex="-1">
        {% if img_found %}
          <img src="{{ project.image }}" alt="" loading="lazy">
        {% else %}
          <span class="project-placeholder"><i class="fas fa-image"></i></span>
        {% endif %}
      </a>
      <div class="project-card-body">
        <h2 class="project-card-title"><a href="{{ project.url }}">{{ project.title }}</a></h2>
        <p class="project-card-tagline">{{ project.tagline }}</p>
        <div class="project-card-foot">
          <div class="project-card-tags">
            {% for tag in project.tags %}<span class="pill tag-filter" data-tag="{{ tag }}">{{ tag }}</span>{% endfor %}
          </div>
          {% if live_link %}
            <a class="button primary small" href="{{ live_link }}">Try it out</a>
          {% else %}
            <span class="project-soon">Coming soon</span>
          {% endif %}
        </div>
      </div>
    </li>
  {% endfor %}
</ul>

<style>
  .project-grid { list-style: none; padding: 0; margin: 2em 0 0; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.5em; }
  @media (max-width: 736px) { .project-grid { grid-template-columns: 1fr; } }
  .project-card { display: flex; flex-direction: column; margin: 0; padding: 0; border: 1px solid #e6e6e6; border-radius: 10px; overflow: hidden; background: #fff; }
  .project-thumb { display: block; border-bottom: 0; aspect-ratio: 1200 / 630; background: #eef1f0; }
  .project-thumb img { display: block; width: 100%; height: 100%; object-fit: cover; }
  .project-placeholder { display: flex; height: 100%; align-items: center; justify-content: center; color: #9bb; font-size: 2em; }
  .project-card-body { display: flex; flex-direction: column; flex: 1; padding: 1em 1.2em 1.2em; }
  .project-card-title { margin: 0; font-size: 1.25em; }
  .project-card-title a { color: #777; border-bottom: 0; text-decoration: underline; }
  .project-card-tagline { margin: 0.4em 0 0; color: #999; line-height: 1.5; }
  .project-card-foot { display: flex; justify-content: space-between; align-items: center; gap: 0.8em; flex-wrap: wrap; margin-top: auto; padding-top: 1em; }
  .project-card-tags .pill { margin: 0 0.4em 0 0; }
  .project-card-foot .button { min-width: 0; }
  .project-soon { font-size: 0.9em; color: #999; }
</style>

<!-- Project Filter Script -->
<script>
  const input = document.getElementById("searchInput");
  const button = document.querySelector(".search-icon");
  const cards = document.querySelectorAll(".project-card");

  function filterProjects() {
    const query = input.value.toLowerCase();
    cards.forEach(card => {
      const text = card.textContent.toLowerCase();
      const tags = card.getAttribute("data-tags").toLowerCase();
      card.style.display = (text.includes(query) || tags.includes(query)) ? "" : "none";
    });
  }

  input.addEventListener("input", filterProjects);
  button.addEventListener("click", filterProjects);

  // Clickable tag pills to auto-fill and filter
  document.querySelectorAll('.tag-filter').forEach(pill => {
    pill.addEventListener('click', function() {
      input.value = this.getAttribute('data-tag');
      filterProjects();
    });
  });
</script>
