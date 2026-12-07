---
layout: default
title: Articles
---

<section class="home-intro">
  <p class="eyebrow">Evidence-led stories</p>
  <h1>Research, made readable.</h1>
  <p>Explore public-facing articles built from reviewed analysis, with the sources and publication-ready results alongside each story.</p>
</section>

<section aria-labelledby="articles-heading">
  <div class="section-heading">
    <h2 id="articles-heading">Latest articles</h2>
    {% assign articles = site.pages | where: "layout", "article" | sort: "date" | reverse %}
    <span class="article-count">{{ articles.size }} {% if articles.size == 1 %}article{% else %}articles{% endif %}</span>
  </div>
  <div class="article-list">
    {% for article in articles %}
      <a class="article-card" href="{{ article.url | relative_url }}">
        <p class="eyebrow">{{ article.region | default: "Article" }}</p>
        <h3>{{ article.title }}</h3>
        <p>{{ article.description }}</p>
        <span class="read-link">Read article →</span>
      </a>
    {% else %}
      <p>New articles will appear here as they are published.</p>
    {% endfor %}
  </div>
</section>
