---
layout: default
title: Projects
permalink: /projects/
---

<h1 style="text-align: center;">Projects</h1>
<p class="subheading" style="text-align: center;">Things I've built, mostly with an LLM doing the actual coding (I just handled the font sizes).</p>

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
    {% if project.external_url %}
      {% assign link = project.external_url %}
    {% else %}
      {% assign link = project.url | relative_url %}
    {% endif %}
    <li class="blog-preview" data-tags="{{ project.tags | join: ' ' }}">
      <a href="{{ link }}">
        <div class="title-row">
          <h2 class="blog-title">{{ project.title }}</h2>
          <span class="blog-meta">{{ project.date | date: "%b %d, %Y" }}</span>
        </div>
        <p class="blog-snippet">{{ project.description }}</p>
      </a>

      <!-- Tag pills (clickable) -->
      <div class="tag-pills">
        {% for tag in project.tags %}
          <span class="pill tag-filter" data-tag="{{ tag }}">{{ tag }}</span>
        {% endfor %}
      </div>
    </li>
  {% endfor %}
</ul>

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