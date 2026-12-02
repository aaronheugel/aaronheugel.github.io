---
layout: default
title: Home
---

<div class="room-grid">
  <div class="reading-column">
    <p class="welcome-note">Welcome. I’m a writer based in Queens. My work explores the quiet intersections of place, memory, and the everyday — through essays, poetry, and longer reflections.</p>

    <section aria-labelledby="room-writing-heading">
      <h2 id="room-writing-heading" class="section-heading">Writing</h2>

      {% include writing-list.html limit=5 featured_first=true empty_message="New writing will appear here soon." %}

      {% if site.writing.size > 5 %}
      <p class="all-writing-wrap"><a href="{{ '/writing/' | relative_url }}">All writing &rarr;</a></p>
      {% endif %}
    </section>
  </div>
  {% include chapbook-shelf.html show_colophon=true %}
</div>
