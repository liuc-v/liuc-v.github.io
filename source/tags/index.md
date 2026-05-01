---
title: 标签
date: 2026-01-01 00:00:00
layout: page
type: tags
---

## 标签云

<div class="tag-cloud" style="margin-top:2rem;">
  <% site.tags.each(tag => { %>
    <a href="<%- url_for('/tags/' + tag.name + '/') %>" class="tag-item">
      <%= tag.name %> <span class="count">(<%= tag.posts.length %>)</span>
    </a>
  <% }); %>
  <% if (!site.tags.length) { %>
    <p style="color:#475569;">还没有标签，写几篇文章后会自动生成~</p>
  <% } %>
</div>
