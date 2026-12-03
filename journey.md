---
layout: default
permalink: /journey/
---

<div class="block">
  <p class="label">Journey</p>
  <div class="journey">
    <div class="wheel-wrap">
      <div class="wheel-line"></div>
      <div class="wheel" id="wheel" tabindex="0" aria-label="Career milestones, use arrow keys to move"></div>
      <div class="wheel-btns">
        <button id="wheel-up" type="button">↑ Newer</button>
        <button id="wheel-down" type="button">Older ↓</button>
      </div>
    </div>
    <div class="detail-card">
      <div class="d-top fade" id="d-top">
        <p class="d-phase" id="d-phase"></p>
        <p class="d-head" id="d-head"></p>
      </div>
      <div class="d-body" id="detail" aria-live="polite"></div>
      <div class="d-foot fade" id="d-foot"></div>
    </div>
  </div>
</div>
