---
# 这是 YAML 注释，本段用于Jekyll 识别 Front Matter 规则
layout: null
---
<!-- 添加显示当前时间代码时添加了上述开头，必须是null或者删掉layout这一行，如果使用默认default或者其他样式必须配置额外文件 -->


# 李政 (Li&#x30c;, Zhe&#x300;ng) ☑

## Contacts
- Email: ilizheng@msn.com
- Address: School of Aeronautics & Astronautics, Shanghai Jiao Tong University, 800 Dongchuan RD. Minhang District, Shanghai 200240, China

## Research interests
- Machine Learning: Algorithms and Analysis of Neural Networks for Solving Partial Differential Equations
- Finite Element Method: A Priori Error Estimates, A Posteriori Error Estimates and Adaptivity
- PDE-constrained Optimization: Numerical Analysis and Optimization Algorithms
- Phase-field Model and Fractional Differential Equations: Numerical Methods, Inverse Problems and Applications

## Education
- 2011.9-2018.6: Ph.D., Computational Mathematics, [School of Mathematical Sciences](https://math.ecnu.edu.cn/ "Math@ECNU"), [East China Normal University](https://www.ecnu.edu.cn/ "ECNU") <!--Thesis: Numerical Methods for Some Nonlocal and Nonlinear Problems, Supervisor: Prof. Danping Yang-->
- 2016.1-2017.1: Visiting Scholar, [Department of Mathematics](http://math.sc.edu "Math") & [Interdisciplinary Mathematics Institute](https://sc.edu/study/colleges_schools/artsandsciences/mathematics/research/imi/index.php "Historic IMI"), [University of South Carolina](https://sc.edu "UofSC") <!-- Project: Numerical Analysis and Applications of Phase-field Model and Fractional Differential Equations, Supervisor: Prof. Hong Wang-->
- 2007.9-2011.6: B.S., Information and Computing Sciences, [School of Mathematics](https://www.math.sdu.edu.cn/ "Math@SDU"), [Shandong University](https://www.sdu.edu.cn/ "SDU")

## Positions & Activities 
- 2023.2-2026.1: Postdoctoral Scholar/Assistant Researcher, [School of Aeronautics and Astronautics](https://www.aero.sjtu.edu.cn/ "SAA"), [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/ "SJTU") <!-- Project: Neural Networks for Solving Partial Differential Equations, Mentor: Associate Prof. Hui Xu -->
- 2018.8-2022.7: Instructor, [College of Arts and Sciences](wlxy.shmtu.edu.cn/ "CAS"), [Shanghai Maritime University](www.shmtu.edu.cn/ "SHMTU")

## Publications
### Preprints
- [ ] arXiv:[2402.05067](https://arxiv.org/abs/2402.05067)


### Journal Papers
1. _[A new coupled subdiffusion model and its partitioned time-stepping algorithm](https://doi.org/10.4208/jcm.2504-m2025-0005 )_, [Journal of Computational Mathematics](https://www.letpub.com.cn/index.php?journalid=4366&page=journalapp&view=detail), 44:3 (2026), 634--649.<!-- Online 2025-05-09, J COMPUT MATH: CiteScore（Q3), JIF(Q2), JCI(Q3), 中科院SCI分区（2023四四, 2022四三）, 中国数学会(T1) -->
4. _[A parallel domain decomposition method for the fully-mixed Stokes-dual-permeability fluid flow model with Beavers-Joseph interface conditions](https://doi.org/10.4208/cicp.OA-2023-0258)_,  [Communications in Computational Physics](https://www.letpub.com.cn/index.php?journalid=1909&page=journalapp&view=detail), 36:2 (2024), 551--580. <!-- online 202403, COMMUN COMPUT PHYS: CiteScore（Q1), JIF(Q1), JCI(Q1), 中科院SCI分区（2022二一, 2023三四, 2024三三）, 中国数学会(T1) -->
3. _[Matrices Whose Powers Are Eventually Triangular](https://doi.org/10.2298/FIL2326867M)_, 	[Filomat](https://www.letpub.com.cn/index.php?journalid=2835&page=journalapp&view=detail), [37:26 (2023)](https://www.pmf.ni.ac.rs/filomat-content/2023/37-26/FILOMAT%2037-26.html), 8867--8885. <!-- FILOMAT: CiteScore（Q3), JIF(Q2), JCI(Q3), 中科院SCI分区（2022四四） -->
2. _[A space-time fractional phase-field model with tunable sharpness and decay behavior and its efficient numerical simulation](https://doi.org/10.1016/j.jcp.2017.06.036)_, [Journal of Computational Physics](https://www.letpub.com.cn/index.php?journalid=4368&page=journalapp&view=detail), 347 (2017), 20--38. <!-- online 20170628, J COMPUT PHYS: CiteScore（Q1), JIF(Q1), JCI(Q1), 中科院SCI分区（2022二一，Top）, 中国数学会(T1) -->
1. _[A variable-order fractional differential equation model of shape memory polymers](https://doi.org/10.1016/j.chaos.2017.04.042)_, [Chaos, Solitons & Fractals](https://www.letpub.com.cn/index.php?journalid=1624&page=journalapp&view=detail), 102 (2017): 473--485. <!-- online 20170523, CHAOS SOLITON FRACT: CiteScore（Q1), JIF(Q1), JCI(Q1), 中科院SCI分区（2022一一, Top） -->

## Grants
1. NSFC, Participant
4. NSFC, Participant
3. NSFC, Participant
2. NSFC No. xxxxxxxx, A011701, 201601-201912, Participant
1. NSFC No. xxxxxxxx, A011701, 201301-201512, Participant

## Teaching
### Specialized Courses
- Numerical Methods for Differential Equations
- Numerical Analysis
- Numerical Optimization
  
### Common Courses
* Probability and Statistics
* Linear Algebra
+ Advanced Mathematics
+ Mathematical Modeling and Mathematical Experiments



<!-- 添加代码显示当前时间 -->
<div style="text-align:center; margin-top: 30px;">
  <p id="clock" style="font-size:22px;">加载中…</p>
</div>

<script>
let baseTime = null;
let basePerf = null;
let isLocal = false;

function tick() {
  if (baseTime === null || basePerf === null) {
    document.getElementById('clock').textContent = "同步网络时间中...";
    return;
  }
  const nowMs = baseTime + (performance.now() - basePerf);
  const d = new Date(nowMs);
  const text = d.toLocaleString(undefined, {
    hour12: false,
    weekday: 'long',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  });
  document.getElementById('clock').textContent =
    isLocal ? `${text}（本地时间）` : text;
}

async function syncServerTime() {
  try {
    const start = performance.now();
    const res = await fetch('https://utctime.app/api/now/Asia/Shanghai', {
      cache: 'no-store'
    });
    const end = performance.now();
    const data = await res.json();
    // utc_iso 是带 Z 的 UTC 时间，解析后由 JS 按本地时区显示
    const serverUnix = new Date(data.utc_iso).getTime();
    if (Number.isNaN(serverUnix)) throw new Error('服务器时间解析失败');
    const rtt = end - start;
    const compensated = serverUnix + rtt / 2;
    baseTime = compensated;
    basePerf = end;
    isLocal = false;
  } catch (e) {
    console.warn('网络时间同步失败，切换本地时间', e);
    baseTime = Date.now();
    basePerf = performance.now();
    isLocal = true;
  }
  tick();
}

syncServerTime();
setInterval(tick, 1000);
</script>
<!-- 添加代码显示当前时间 end -->
