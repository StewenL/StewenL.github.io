---
title: "Group Projects"
layout: default
icon: fa-solid fa-user
order: 1
---

<style>
  @media (min-width: 1200px) {
    #panel-wrapper {
      display: none;
    }

    main,
    #tail-wrapper {
      width: 100% !important;
    }
  }
</style>

<h3>A list of the group projects that I've worked on</h3>

{% include lang.html %}

{% assign all_posts = site.posts | where: 'categories', 'Group Projects' %}

{% assign pinned = all_posts | where: 'pin', 'true' %}
{% assign default = all_posts | where_exp: 'item', 'item.pin != true and item.hidden != true' %}

{% assign posts = pinned | concat: default %}

<div id="post-list" class="flex-grow-1 px-xl-1">
  {% for post in posts %}
    {% include post-card.html %}
  {% endfor %}
</div>
<!-- #post-list -->

{% if paginator.total_pages > 1 %}
  {% include post-paginator.html %}
{% endif %}