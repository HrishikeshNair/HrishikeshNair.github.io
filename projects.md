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

<!-- Project List -->
{% assign projects = site.projects | sort: 'date' | reverse %}
<ul class="blog-list">
  {% for project in projects %}
    {% comment %} The title only becomes a link once the project's page exists (or it points somewhere external). {% endcomment %}
    {% assign app_file = project.link | append: 'index.html' %}
    {% assign app_found = site.static_files | where: "path", app_file | first %}
    {% if project.external_url %}
      {% assign live_link = project.external_url %}
    {% elsif app_found %}
      {% assign live_link = project.link %}
    {% else %}
      {% assign live_link = nil %}
    {% endif %}
    <li class="blog-preview" data-tags="{{ project.tags | join: ' ' }}">
      <div class="title-row">
        {% if live_link %}
          <h2 class="blog-title"><a href="{{ live_link }}">{{ project.title }}</a></h2>
          <span class="blog-meta">{{ project.date | date: "%b %d, %Y" }}</span>
        {% else %}
          <h2 class="blog-title project-soon">{{ project.title }}</h2>
          <span class="blog-meta">Coming soon</span>
        {% endif %}
      </div>
      <div class="project-body">
        {{ project.content }}
      </div>

      <!-- Tag pills (clickable) -->
      <div class="tag-pills">
        {% for tag in project.tags %}
          <span class="pill tag-filter" data-tag="{{ tag }}">{{ tag }}</span>
        {% endfor %}
      </div>
    </li>
  {% endfor %}
</ul>

<style>
  .project-body p { margin: 0.6em 0; line-height: 1.6; }
  .blog-title.project-soon { text-decoration: none; }
</style>

<!-- Project Filter Script -->
<script>
  const input = document.getElementById("searchInput");
  const button = document.querySelector(".search-icon");
  const projects = document.querySelectorAll(".blog-preview");

  function filterProjects() {
    const query = input.value.toLowerCase();
    projects.forEach(project => {
      const text = project.innerText.toLowerCase();
      const tags = project.getAttribute("data-tags").toLowerCase();
      project.style.display = (text.includes(query) || tags.includes(query)) ? "block" : "none";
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