---
# Unlisted page: reachable at /passages/ but not shown in the sidebar.
layout: page
title: Passage finder
permalink: /passages/
---

<link rel="stylesheet" href="{{ '/assets/css/passages.css' | relative_url }}">

<div id="passage-finder" class="passages" data-src="{{ '/assets/data/capital-passages.json' | relative_url }}">
  <noscript>The passage finder needs JavaScript.</noscript>
</div>

<script src="{{ '/assets/js/passages.js' | relative_url }}" defer></script>
