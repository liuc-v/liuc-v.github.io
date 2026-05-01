---
title: 分类
date: 2026-01-01 00:00:00
layout: page
type: categories
---

## 文章分类

<div style="margin-top:2rem;display:flex;flex-direction:column;gap:1rem;">
  <% site.categories.each(cat => { %>
    <a href="<%- url_for('/categories/' + cat.name + '/') %>" style="display:flex;align-items:center;justify-content:space-between;padding:1rem 1.25rem;background:rgba(255,255,255,.025);border:1px solid rgba(255,255,255,.07);border-radius:10px;transition:all .2s;" onmouseover="this.style.borderColor='rgba(125,211,252,.3)';this.style.transform='translateX(4px)'" onmouseout="this.style.borderColor='rgba(255,255,255,.07)';this.style.transform='none'">
      <span style="font-weight:600;color:#e2e8f0;"><%= cat.name %></span>
      <span style="font-size:.8rem;color:#475569;"><%= cat.posts.length %> 篇</span>
    </a>
  <% }); %>
  <% if (!site.categories.length) { %>
    <p style="color:#475569;">还没有分类，写几篇文章后会自动生成~</p>
  <% } %>
</div>
