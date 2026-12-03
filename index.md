---
layout: default
---

<p class="intro">{{ site.bio }}</p>

<div class="block">
  <p class="label">Highlights</p>
  <div class="cards">
    <div class="card">
      <p class="meta"><span class="kind def">Defend</span>Celestica · Current</p>
      <h3>AI server platform validation</h3>
      <p>Leading validation of AI-focused server platforms, bringing a firmware security lens to the work.</p>
    </div>
    <div class="card">
      <p class="meta"><span class="kind def">Defend</span>Atos / Eviden</p>
      <h3>Secure boot under attack</h3>
      <p>Tested the boot chain against wrong-key, corrupted-hash, downgrade, and rollback attacks on servers up to 32 sockets.</p>
    </div>
    <div class="card">
      <p class="meta"><span class="kind atk">Attack</span>Atos / Eviden</p>
      <h3>~20 management-plane vulnerabilities</h3>
      <p>Found default credentials, privilege escalation, and OpenSSH CVE exposure in Redfish and IPMI, and drove every fix to closure.</p>
    </div>
    <div class="card">
      <p class="meta"><span class="kind atk">Attack</span>SMU</p>
      <h3>Pulling keys out of a chip</h3>
      <p>Recovered a full 80-bit PRESENT key with power analysis, and bypassed a password check by voltage glitching.</p>
    </div>
    <div class="card">
      <p class="meta"><span class="kind atk">Attack</span>ACM MobiCom</p>
      <h3>Robot privacy leakage</h3>
      <p>Showed a robot's power and radio signals leak user identity and activity, identifying users with over 99% accuracy.</p>
    </div>
    <div class="card">
      <p class="meta"><span class="kind atk">Attack</span>Tata Power SED</p>
      <h3>Breaking defense crypto</h3>
      <p>Hunted for weaknesses in a custom SSL stack, key exchange, and VPN for a defense messaging platform.</p>
    </div>
  </div>
</div>

<div class="block">
  <p class="label">Publications</p>
  <div class="item">
    <h3>WiP: An Unobtrusive RF Sensing Solution for Passive Human-Robot Interaction Verification</h3>
    <p><strong>V. Arumugam</strong>, Z. Deng, C. Wang · ACM MobiCom 2026 · Short paper · <a href="https://dl.acm.org/doi/10.1145/3795866.3844759" target="_blank" rel="noopener">Paper</a></p>
  </div>
  <div class="item">
    <h3>An Unobtrusive RF Sensing Solution for Passive Human-Robot Interaction Verification</h3>
    <p>M.S. Thesis, SMU, 2025 · Featured in the SMU Lyle 2025 Annual Report · <a href="https://scholar.smu.edu/engineering_compsci_etds/52/">Thesis</a> · <a href="https://github.com/webee-6/Quadruped-User-Identification">Code</a></p>
  </div>
</div>

<div class="block">
  <p class="label">Journey</p>
  <div class="legend">
    <span><i class="role"></i>Role</span>
    <span><i class="research"></i>Research</span>
    <span><i class="award"></i>Award</span>
    <span><i class="edu"></i>Education</span>
  </div>
  <div class="journey">
    <div class="wheel-wrap">
      <div class="wheel" id="wheel" tabindex="0" aria-label="Career years, use arrow keys to move"></div>
      <div class="wheel-line"></div>
      <div class="wheel-btns">
        <button id="wheel-up" type="button">↑ Newer</button>
        <button id="wheel-down" type="button">Older ↓</button>
      </div>
    </div>
    <div class="detail" id="detail" aria-live="polite"></div>
  </div>
</div>

<script src="{{ '/assets/js/journey.js' | relative_url }}"></script>
