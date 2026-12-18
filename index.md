---
layout: default
---

<p id="clock">加载中…</p>

<script>
function tick() {
  document.getElementById('clock').textContent =
    new Date().toLocaleString('zh-CN', { hour12: false });
}
tick();
setInterval(tick, 1000);
</script>
