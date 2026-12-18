---
layout: null
---

<div style="text-align:center; margin-top: 30px;">
  <p id="clock" style="font-size:22px;">Loading…</p>
</div>

<script>
function tick() {
  document.getElementById('clock').textContent =
    new Date().toLocaleString('zh-CN', { hour12: false, weekday: 'long'});
}
tick();
setInterval(tick, 1000);
</script>
