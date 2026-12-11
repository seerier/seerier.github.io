---
# Dedicated Publications index page, built the same way as the Selected
# Projects page (content/projects/_index.md). The example pages inside this
# folder stay hidden on their own.
title: 'Publications'
date: 2026-12-10
type: landing
cms_exclude: true

design:
  # Section spacing
  spacing: '5rem'

# Page sections
sections:
  - block: collection
    content:
      title: Publications
      filters:
        folders:
          - publications
      # 0 = show all publications (the block defaults to 5)
      count: 0
    design:
      view: citation
      # Same card size as the Selected Projects page (site override in
      # layouts/_partials/views/citation--start.html and citation.html).
      wide_cards: true
---
