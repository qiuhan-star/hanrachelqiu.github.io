---
permalink: /
title: "About"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---
<style>
  .home-hero{display:grid;grid-template-columns:240px 1fr;gap:28px;align-items:start;margin:0 0 2.2rem 0}
  .hero-card{background:#faf9f6;border:1px solid #e8e4dc;border-radius:12px;padding:22px 18px;text-align:center}
  .hero-photo{width:150px;height:150px;border-radius:50%;object-fit:cover;object-position:center 30%;margin:0 auto 14px;display:block;border:3px solid #fff;box-shadow:0 2px 10px rgba(0,0,0,.08)}
  .hero-links{display:flex;flex-direction:column;gap:7px;font-size:.88rem}
  .hero-links a{color:#2f5d50;text-decoration:none}
  .hero-links a:hover{text-decoration:underline}
  .hero-motto{margin:16px 0 0;font-style:italic;font-size:.86rem;line-height:1.5;color:#6b6b5f}
  .hero-name{margin:0 0 .7em;font-size:2.05rem;line-height:1.2}
  .hero-zhname{font-weight:400;color:#6b6b5f;font-size:1.35rem}
  .hero-intro p{margin:0 0 .95em}
  .hero-actions{display:flex;flex-wrap:wrap;gap:12px;margin:1.25rem 0 0}
  .btn-hero,.btn-hero:visited{display:inline-block;background:#2f5d50;color:#fff!important;padding:10px 18px;border-radius:8px;font-weight:600;font-size:.95rem;text-decoration:none!important}
  .btn-hero:hover,.btn-hero:focus{background:#254a40;color:#fff!important}
  .btn-hero.ghost,.btn-hero.ghost:visited{background:transparent;color:#2f5d50!important;border:1.5px solid #2f5d50}
  .btn-hero.ghost:hover,.btn-hero.ghost:focus{background:rgba(47,93,80,.08);color:#2f5d50!important}
  .home-cols{display:grid;grid-template-columns:1.6fr 1fr;gap:36px;align-items:start}
  .home-side h2:first-child{margin-top:0}
  .tag-pills{display:flex;flex-wrap:wrap;gap:8px;margin:.5rem 0 1.6rem}
  .pill{background:rgba(47,93,80,.06);color:#2f5d50;border-radius:999px;padding:6px 14px;font-size:.85rem;font-weight:400}
  .pill.alt{background:#f3f0e8;color:#6b6b5f}
  .side-note{font-size:.9rem;color:#6b6b5f;margin:0 0 .9em}
  .news-table{width:100%;border-collapse:collapse;margin:0}
  #main .news-table{border:none;background:transparent;box-shadow:none}
  #main .news-table td {font-size:16px}
  #main .home-news details summary {font-size:14px;color:#246355;font-weight:600}
  [data-theme="dark"] #main .home-news details summary {color:#b0dbcd}
  #main .news-table tr,
  #main .news-table td,
  #main .news-table th{border:none;background:transparent}
  .news-table td{border:none;padding:7px 0;vertical-align:top;line-height:1.55}
  .news-table .news-date{white-space:nowrap;width:84px;color:#6b6b5f;font-weight:600;font-size:14px;padding-right:14px}
  .news-table a{font-weight:600}
  .news-sub{margin:1.1rem 0 0;font-size:.92rem;color:#6b6b5f;font-weight:600;letter-spacing:.03em}
  .home-broad{margin:0}
  .broad-row{display:flex;align-items:baseline;gap:18px;flex-wrap:wrap;margin:0 0 1.1rem}
  @media(max-width:860px){
  .home-hero,.home-cols{grid-template-columns:1fr}
  .hero-card{max-width:320px;margin:0 auto}
  .home-side{border-top:1px solid #e8e4dc;padding-top:1.5rem}
  .broad-row{align-items:flex-start;gap:10px}
  .broad-row .news-sub{width:100%}
  }
  /* This sheet is included by the home page only. */
  #main > article.page {
    float:none; width:100%; max-width:1140px; margin:0 auto;
    padding:0; box-sizing:border-box;
  }
  #main .page__inner-wrap > header .page__title {display:none}
  #main .home-hero {grid-template-columns:clamp(246px,24%,280px) minmax(0,1fr);gap:clamp(28px,4vw,56px)}
  #main .home-hero, #main .home-cols, #main .home-broad {overflow-wrap:anywhere}
  #main .home-hero > *, #main .home-cols > *, #main .home-broad > * {min-width:0}
  #main .hero-card {width:100%;box-sizing:border-box;padding:24px 12px}
  #main .hero-card .hero-photo {width:156px;height:156px;margin:0 auto 18px;padding:0}
  #main .hero-links {font-size:14px;gap:10px}
  #main .hero-links a,#main .hero-intro p a {color:#246355;text-decoration:none}
  #main .home-hero a:hover {text-decoration:underline}
  #main .hero-card .hero-motto {font-size:15px;margin:20px 0 0}
  #main .hero-intro .hero-name {font:600 clamp(29px,3.15vw,41px)/1.2 Georgia,serif;margin:0 0 20px}
  #main .hero-zhname {font-size:.6em;white-space:nowrap;font-family:"Songti SC","STSong","SimSun",Georgia,serif;font-weight:400;color:#93a29b;letter-spacing:.04em}
  .hero-zhname ruby rt {font-size:.62em;font-weight:400;color:#a9b4af}
  .hero-zhname ruby + ruby {margin-left:2px}
  #main .hero-intro p {font-size:17px;line-height:1.6;margin:0 0 14px}
  #main .hero-actions {margin:20px 0 0}
  #main .hero-actions a {font-size:16px}
  #main .home-cols {grid-template-columns:minmax(0,1.6fr) minmax(0,1fr)}
  #main .home-cols h2:first-child {margin-top:0}
  /* 第二行：Beyond Academia 通栏，兴趣/语言上下两组、标签内联 */
  #main .home-broad {border-top:1px solid rgba(115,136,126,.28);padding-top:1.7rem;margin-top:.4rem}
  #main .home-broad h2:first-child {margin-top:0}
  #main .broad-row {display:flex;align-items:baseline;gap:18px;flex-wrap:wrap;margin:0 0 1.1rem}
  #main .broad-row:last-child {margin-bottom:0}
  #main .broad-row .news-sub {margin:0;flex:0 0 auto;white-space:nowrap}
  #main .broad-row .tag-pills {margin:0}
  /* 标题统一墨绿短竖线装饰 */
  #main .home-news h2::before, #main .home-side h2::before, #main .home-broad h2::before {
    content:""; display:inline-block; width:4px; height:.95em; background:#2f5d50;
    border-radius:2px; margin-right:10px; vertical-align:-0.08em;
  }
  [data-theme="dark"] #main .home-news h2::before,
  [data-theme="dark"] #main .home-side h2::before,
  [data-theme="dark"] #main .home-broad h2::before {background:#80b8a7}
  [data-theme="dark"] #main .hero-card, [data-theme="dark"] #main .pill {background:#202e32;border-color:#405455;color:#c9e7df}
  [data-theme="dark"] #main :is(.hero-links a,.hero-intro p a,.hero-zhname,.hero-motto,.side-note,.news-table .news-date,.news-sub) {color:#b0dbcd}
  [data-theme="dark"] #main .btn-hero.ghost {color:#b0dbcd!important;border-color:#80b8a7}
  [data-theme="dark"] #main .home-broad {border-color:#405455}
  @media(max-width:860px){
    #main .home-hero,#main .home-cols {grid-template-columns:minmax(0,1fr);gap:24px}
    #main .hero-card {max-width:540px;padding:12px;display:grid;grid-template-columns:86px minmax(0,1fr);gap:10px;align-items:center}
    #main .hero-card .hero-photo {width:86px;height:86px;margin:0}
    #main .hero-links {font-size:13px;gap:6px}
    #main .hero-card .hero-motto {grid-column:1/-1;font-size:13px;margin:0}
    #main .hero-motto br {display:none}
    #main .hero-intro p {font-size:16px}
    #main .hero-actions a {padding:10px 12px;font-size:14px}
  }
  /* Align the entire list under the portrait, with one column for icons. */
  #main .hero-card .hero-links {
    width: 170px; max-width: 100%; margin: 0 auto;
    text-align: left; gap: 2px; align-items: stretch;
  }
  #main .hero-card .hero-links a {
    display: grid; grid-template-columns: 20px minmax(0,1fr);
    align-items: center; column-gap: 10px;
    font-size: 15px; line-height: 1.35; padding: 5px 0;
    text-align: left;
  }
  #main .hero-links a i {width:20px;text-align:center;font-size:16px}
  #main .hero-card .hero-motto {
    border-top:1px solid rgba(115,136,126,.28);
    padding-top:14px; margin:14px auto 0; max-width:190px;
    text-align:center;font-size:14px;
  }
  @media(max-width:860px){
    #main .hero-card .hero-links a {font-size:14px;column-gap:6px}
    #main .hero-card .hero-motto {max-width:none;margin:0;width:100%;padding-top:10px}
  }
</style>

<div data-lang="en" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com" title="rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> Email</a>
<a href="https://scholar.google.com/citations?hl=en&amp;user=c5QcFs4AAAAJ" target="_blank" rel="noopener"><i class="ai ai-google-scholar"></i> Google Scholar</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCID</a>
<a href="https://www.researchgate.net/profile/Han-Qiu-20" target="_blank" rel="noopener"><i class="ai ai-researchgate"></i> ResearchGate</a>
<a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024" target="_blank" rel="noopener"><i class="ai ai-clarivate"></i> Web of Science</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
<a href="https://github.com/qiuhan-star" target="_blank" rel="noopener"><i class="fab fa-github"></i> GitHub</a>
</div>
<p class="hero-motto">"Dare to Dream, <br>Fearless in Adversity, <br>Embrace Passion."</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">Han (Rachel) Qiu <span class="hero-zhname"><ruby>邱<rt>Qiū</rt></ruby><ruby>涵<rt>Hán</rt></ruby></span></h1>
<p>Welcome! I am a Ph.D. Candidate in Public Administration at the <a href="https://www.spa.zju.edu.cn/">School of Public Affairs</a>, <a href="https://www.zju.edu.cn/">Zhejiang University</a>, where I am fortunate to be advised by <a href="https://mypage.zju.edu.cn/en/0022142">Professor Zhongsheng Wu</a>.</p>
<p>I earned my master's degree in Administrative Management from the <a href="https://spa.xmu.edu.cn/">School of Public Affairs</a>, <a href="https://www.xmu.edu.cn/">Xiamen University</a>, under the supervision of <a href="https://spa.xmu.edu.cn/info/1237/3095.htm">Professor Wenxuan Yu</a>.</p>
<p>I earned dual bachelor's degrees in Public Service &amp; Public Policy from <a href="https://www.asu.edu/">Arizona State University</a> and Public Administration from <a href="https://www.hainanu.edu.cn/">Hainan University</a> in 2022, where I was advised by <a href="https://haitc.hainanu.edu.cn/cslm/jzyg/szdw/xzgl.htm">Professor Haiying Lin</a>.</p>
<p>I study how public and nonprofit organizations mobilize and sustain citizen participation in public service delivery. My research examines how incentives, information, and organizational arrangements shape volunteering, charitable giving, and co-production.</p>
<p>Grounded in behavioral public administration, I combine survey and field experiments with computational methods to investigate individual behavior and organizational responses, with particular interests in volunteer retention and government accountability.</p>
<p>I welcome opportunities for international research collaboration and academic exchange.</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 View CV</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">Explore Research →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>Latest News</h2>

<table class="news-table">
<tr><td class="news-date">Dec 2026</td><td>Received the <strong>second prize</strong> in the AgentSociety Research Challenge at Tsinghua University.</td></tr>
<tr><td class="news-date">Oct 2026</td><td>Presented my research at the <strong>AAPA Annual Conference</strong> in Singapore.</td></tr>
<tr><td class="news-date">2026</td><td>New publication in <em>Asia Pacific Journal of Public Administration</em>. · <a href="https://doi.org/10.1080/23276665.2026.2735397">DOI</a></td></tr>
<tr><td class="news-date">Jul 2026</td><td>Presented research at the <strong>Chinese Sociological Association Annual Conference</strong> in Xi'an. · <a href="{{ '/talks/2026-07-10-mobilization-entities' | absolute_url }}">Single vs. Multiple Agents</a> · <a href="{{ '/talks/2026-07-10-mobilized-giving' | absolute_url }}">Mobilized Giving</a></td></tr>
<tr><td class="news-date">Apr 2026</td><td>Presented at the <strong>IRSPM 2026 Conference</strong> in Perth, Australia. · <a href="{{ '/talks/2026-04-08-irspm-coproduction' | absolute_url }}">Conference Details</a></td></tr>
</table>

<details markdown="1">
<summary>Show more</summary>

<table class="news-table">
<tr><td class="news-date">Dec 2024</td><td>Invited to review an AI &amp; Public Affairs education article; recognized as an <strong>"Excellent Reviewer"</strong>. · <a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024">View Details</a></td></tr>
<tr><td class="news-date">Nov 2024</td><td>My research paper earns college acclaim! · <a href="https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw">Read More</a></td></tr>
<tr><td class="news-date">May 2024</td><td>Attended the 20th Cross-Strait and Hong Kong-Macao Public Administration Academic Seminar at the Chinese University of Hong Kong. · <a href="{{ '/talks/2024-05-09-just-transition' | absolute_url }}">Conference Details</a></td></tr>
<tr><td class="news-date">Apr 2024</td><td>Participated in the International Conference on Comparative Public Policy at Tsinghua University, Beijing. · <a href="{{ '/talks/2024-04-19-just-transition' | absolute_url }}">Conference Details</a></td></tr>
<tr><td class="news-date">Dec 2023</td><td>Made my debut at the international academic conference at HKUST, featured in college broadcast! · <a href="{{ '/talks/2023-12-01-agile-governance' | absolute_url }}">Conference Details</a> · <a href="https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg">Read More</a></td></tr>
<tr><td class="news-date">Dec 2023</td><td>Shared my research insights at the college academic salon. · <a href="https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw">Read More</a></td></tr>
<tr><td class="news-date">May 2022</td><td>Graduated <strong>Summa Cum Laude</strong> — heartfelt thanks to my supporters! · <a href="{{ '/news-2022.html' | absolute_url }}">View More</a></td></tr>
</table>

</details>
</section>
<aside class="home-side" markdown="1">
<h2>Research Interests</h2>
<div class="tag-pills">
<span class="pill">Public and Nonprofit Management</span>
<span class="pill">Citizen Participation and Co-production</span>
<span class="pill">Volunteer Management and Retention</span>
<span class="pill">Government Transparency and Accountability</span>
</div>
</aside>
</div>
<section class="home-broad" markdown="1">
<h2>Beyond Academia</h2>
<p class="side-note">A firm believer in the transformative power of public service, committed to making a real difference in the community.</p>
<div class="broad-row">
<p class="news-sub">Interests</p>
<div class="tag-pills">
<span class="pill alt">💃 Latin Dance</span>
<span class="pill alt">🏄 Surfing</span>
<span class="pill alt">🏃 Running</span>
<span class="pill alt">📷 Photography</span>
<span class="pill alt">✏️ Sketching</span>
</div>
</div>
<div class="broad-row">
<p class="news-sub">Languages I'm Learning</p>
<div class="tag-pills">
<span class="pill alt">🇩🇪 German</span>
<span class="pill alt">🇧🇷 Portuguese (Brazil)</span>
</div>
</div>
</section>
</div>

<div data-lang="zh" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="邱涵 Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com" title="rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> 电子邮箱</a>
<a href="https://scholar.google.com/citations?hl=en&amp;user=c5QcFs4AAAAJ" target="_blank" rel="noopener"><i class="ai ai-google-scholar"></i> Google Scholar</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCID</a>
<a href="https://www.researchgate.net/profile/Han-Qiu-20" target="_blank" rel="noopener"><i class="ai ai-researchgate"></i> ResearchGate</a>
<a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024" target="_blank" rel="noopener"><i class="ai ai-clarivate"></i> Web of Science</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
<a href="https://github.com/qiuhan-star" target="_blank" rel="noopener"><i class="fab fa-github"></i> GitHub</a>
</div>
<p class="hero-motto">"敢于梦想，<br>无惧逆境，<br>拥抱热爱。"</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">邱涵 <span class="hero-zhname">Han (Rachel) Qiu</span></h1>
<p>你好！我是邱涵（Han Qiu），英文名 Rachel。现为<a href="https://www.zju.edu.cn/">浙江大学</a><a href="https://www.spa.zju.edu.cn/">公共管理学院</a>行政管理专业博士研究生，导师为<a href="https://mypage.zju.edu.cn/en/0022142">吴中盛教授</a>。</p>
<p>硕士阶段就读于<a href="https://www.xmu.edu.cn/">厦门大学</a><a href="https://spa.xmu.edu.cn/">公共事务学院</a>行政管理专业，导师为<a href="https://spa.xmu.edu.cn/info/1237/3095.htm">于文轩教授</a>。</p>
<p>2022 年获<a href="https://www.asu.edu/">亚利桑那州立大学</a>公共服务与公共政策理学学士与<a href="https://www.hainanu.edu.cn/">海南大学</a>行政管理文学学士；海南大学期间，导师为<a href="https://haitc.hainanu.edu.cn/cslm/jzyg/szdw/xzgl.htm">林海英教授</a>。</p>
<p>我研究公共与非营利组织如何动员并维系公民参与公共服务供给。我的研究考察激励、信息与组织安排如何塑造志愿服务、慈善捐赠与协同生产。</p>
<p>我以行为公共管理学为基础，结合调查与田野实验以及计算方法，探究个体行为与组织响应，尤其关注志愿者留存与政府问责。</p>
<p>欢迎国际研究合作与学术交流的机会。</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 查看简历</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">了解研究 →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>最新动态</h2>

<table class="news-table">
<tr><td class="news-date">2026年12月</td><td>在清华大学主办的 AgentSociety Research Challenge 挑战赛中荣获<strong>二等奖</strong>。</td></tr>
<tr><td class="news-date">2026年10月</td><td>在新加坡举办的<strong>亚洲公共行政学会（AAPA）年会</strong>上报告论文。</td></tr>
<tr><td class="news-date">2026年</td><td>论文发表于 <em>Asia Pacific Journal of Public Administration</em>。&gt;&gt; <a href="https://doi.org/10.1080/23276665.2026.2735397">DOI</a></td></tr>
<tr><td class="news-date">2026年7月</td><td>在<strong>中国社会学会年会</strong>（西安）报告公民动员与自愿捐赠研究。&gt;&gt; <a href="{{ '/zh/talks/2026-07-10-mobilization-entities' | absolute_url }}">单主体 vs. 多主体</a> · <a href="{{ '/zh/talks/2026-07-10-mobilized-giving' | absolute_url }}">动员式捐赠与自愿捐赠</a></td></tr>
<tr><td class="news-date">2026年4月</td><td>赴澳大利亚珀斯参加 <strong>IRSPM 2026 会议</strong>。&gt;&gt; <a href="{{ '/zh/talks/2026-04-08-irspm-coproduction' | absolute_url }}">会议详情</a></td></tr>
</table>

<details markdown="1">
<summary>显示更多</summary>

<table class="news-table">
<tr><td class="news-date">2024年12月</td><td>受邀担任 AI 与公共事务教育类文章审稿人，获评<strong>「优秀审稿人」</strong>。&gt;&gt; <a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024">查看详情</a></td></tr>
<tr><td class="news-date">2024年11月</td><td>我的研究论文获得学院表彰！&gt;&gt; <a href="https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw">了解更多</a></td></tr>
<tr><td class="news-date">2024年5月</td><td>参加在香港中文大学举办的第二十届海峡两岸及港澳公共管理学术研讨会。&gt;&gt; <a href="{{ '/talks/2024-05-09-just-transition' | absolute_url }}">会议详情</a></td></tr>
<tr><td class="news-date">2024年4月</td><td>参加在北京清华大学举办的国际比较公共政策会议。&gt;&gt; <a href="{{ '/talks/2024-04-19-just-transition' | absolute_url }}">会议详情</a></td></tr>
<tr><td class="news-date">2023年12月</td><td>在香港科技大学国际学术会议首秀，并登上学院播报！&gt;&gt; <a href="{{ '/talks/2023-12-01-agile-governance' | absolute_url }}">会议详情</a> · <a href="https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg">了解更多</a></td></tr>
<tr><td class="news-date">2023年12月</td><td>在学院学术沙龙分享我的研究心得。&gt;&gt; <a href="https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw">了解更多</a></td></tr>
<tr><td class="news-date">2022年5月</td><td>以<strong>最优等荣誉</strong>毕业，衷心感谢一路支持我的人！&gt;&gt; <a href="{{ '/zh/news-2022.html' | absolute_url }}">查看更多</a></td></tr>
</table>

</details>
</section>
<aside class="home-side" markdown="1">
<h2>研究方向</h2>
<div class="tag-pills">
<span class="pill">公共与非营利组织管理</span>
<span class="pill">公民参与与协同生产</span>
<span class="pill">志愿者管理与留存</span>
<span class="pill">政府透明与问责</span>
</div>
</aside>
</div>
<section class="home-broad" markdown="1">
<h2>学术之外</h2>
<p class="side-note">坚信公共服务的力量，希望为社群带来切实的改变。</p>
<div class="broad-row">
<p class="news-sub">兴趣爱好</p>
<div class="tag-pills">
<span class="pill alt">💃 拉丁舞</span>
<span class="pill alt">🏄 冲浪</span>
<span class="pill alt">🏃 跑步</span>
<span class="pill alt">📷 摄影</span>
<span class="pill alt">✏️ 速写</span>
</div>
</div>
<div class="broad-row">
<p class="news-sub">正在学的语言</p>
<div class="tag-pills">
<span class="pill alt">🇩🇪 德语</span>
<span class="pill alt">🇧🇷 葡萄牙语（巴西）</span>
</div>
</div>
</section>
</div>

<div data-lang="ko" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="한치우 Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com" title="rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> 이메일</a>
<a href="https://scholar.google.com/citations?hl=en&amp;user=c5QcFs4AAAAJ" target="_blank" rel="noopener"><i class="ai ai-google-scholar"></i> Google Scholar</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCID</a>
<a href="https://www.researchgate.net/profile/Han-Qiu-20" target="_blank" rel="noopener"><i class="ai ai-researchgate"></i> ResearchGate</a>
<a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024" target="_blank" rel="noopener"><i class="ai ai-clarivate"></i> Web of Science</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
<a href="https://github.com/qiuhan-star" target="_blank" rel="noopener"><i class="fab fa-github"></i> GitHub</a>
</div>
<p class="hero-motto">"꿈을 향해 도전하고, <br>역경을 두려워하지 않으며, <br>열정을 품습니다."</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">한치우 <span class="hero-zhname">邱涵 Han (Rachel) Qiu</span></h1>
<p>안녕하세요! 저는 한치우(邱涵, Han Qiu)라고 합니다. 영어 이름은 Rachel입니다. 현재 저장대학교(浙江大学) 공공관리대학(公共管理学院) 행정관리 전공 박사과정에 재학 중이며, 우중성(吴中盛) 교수의 지도를 받고 있습니다.</p>
<p>샤먼대학교(厦门大学) 공공사무학원(公共事务学院)에서 행정관리(Administrative Management) 석사 학위를 받았으며, 위원쉬안(于文轩) 교수의 지도를 받았습니다.</p>
<p>애리조나 주립대학교(Arizona State University, 2022)에서 공공서비스 및 공공정책 학사, 하이난대학교(海南大学, 2022)에서 행정관리 학사 학위를 받았으며, 지도교수는 린하이잉(林海英) 교수였습니다.</p>
<p>저는 공공·비영리 조직이 공공서비스 전달에서 시민 참여를 어떻게 동원하고 지속시키는지 연구합니다. 인센티브, 정보, 조직적 요소가 자원봉사, 자선 기부, 협동 생산(co-production)을 어떻게 형성하는지를 분석합니다.</p>
<p>행동공공행정학에 기반하여 설문·현장 실험과 계산 방법을 결합해 개인 행동과 조직의 대응을 탐구하며, 특히 자원봉사자 유지와 정부 책무성에 큰 관심을 가지고 있습니다.</p>
<p>국제 연구 협력과 학술 교류의 기회를 언제든 환영합니다.</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 이력서 보기</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">연구 알아보기 →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>최신 소식</h2>

<table class="news-table">
<tr><td class="news-date">2026년 12월</td><td>칭화대학교(清华大学) 주최 AgentSociety Research Challenge에서 <strong>2등상</strong>을 수상했습니다.</td></tr>
<tr><td class="news-date">2026년 10월</td><td>싱가포르에서 열린 <strong>AAPA 연례학술대회</strong>에서 연구를 발표했습니다.</td></tr>
<tr><td class="news-date">2026년</td><td><em>Asia Pacific Journal of Public Administration</em>에 논문이 게재되었습니다. · <a href="https://doi.org/10.1080/23276665.2026.2735397">DOI</a></td></tr>
<tr><td class="news-date">2026년 7월</td><td>시안(西安)에서 열린 <strong>중국사회학회 연례학술대회</strong>에서 시민 동원과 자발적 기부 연구를 발표했습니다. · <a href="{{ '/talks/2026-07-10-mobilization-entities' | absolute_url }}">단일 주체 대 다중 주체</a> · <a href="{{ '/talks/2026-07-10-mobilized-giving' | absolute_url }}">동원된 기부와 자발적 기부</a></td></tr>
<tr><td class="news-date">2026년 4월</td><td>호주 퍼스에서 열린 <strong>IRSPM 2026 학술대회</strong>에서 발표했습니다. · <a href="{{ '/talks/2026-04-08-irspm-coproduction' | absolute_url }}">학술대회 상세</a></td></tr>
</table>

<details markdown="1">
<summary>더 보기</summary>

<table class="news-table">
<tr><td class="news-date">2024년 12월</td><td>AI·공공행정 교육 논문의 초청 심사위원을 맡아 <strong>「우수 심사위원」</strong>으로 선정되었습니다. · <a href="https://www.webofscience.com/wos/author/record/LTM-0273-2024">상세 보기</a></td></tr>
<tr><td class="news-date">2024년 11월</td><td>제 연구 논문이 단과대학의 찬사를 받았습니다! · <a href="https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw">자세히 보기</a></td></tr>
<tr><td class="news-date">2024년 5월</td><td>홍콩 중문대학교(香港中文大学)에서 열린 제20회 해협양안 및 홍콩·마카오 공공행정 학술세미나에 참석했습니다. · <a href="{{ '/talks/2024-05-09-just-transition' | absolute_url }}">학술대회 상세</a></td></tr>
<tr><td class="news-date">2024년 4월</td><td>베이징 칭화대학교(清华大学)에서 열린 국제비교공공정책학회에 참여했습니다. · <a href="{{ '/talks/2024-04-19-just-transition' | absolute_url }}">학술대회 상세</a></td></tr>
<tr><td class="news-date">2023년 12월</td><td>홍콩과기대학교(香港科技大学) 국제학술대회에서 첫 발표를 진행하고 단과대학 방송에 소개되었습니다! · <a href="{{ '/talks/2023-12-01-agile-governance' | absolute_url }}">학술대회 상세</a> · <a href="https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg">자세히 보기</a></td></tr>
<tr><td class="news-date">2023년 12월</td><td>단과대학 학술 살롱에서 제 연구 통찰을 공유했습니다. · <a href="https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw">자세히 보기</a></td></tr>
<tr><td class="news-date">2022년 5월</td><td><strong>최우등(Summa Cum Laude)</strong> 성적으로 졸업하며 지지해 주신 분들께 감사드립니다! · <a href="{{ '/news-2022.html' | absolute_url }}">더 보기</a></td></tr>
</table>

</details>
</section>
<aside class="home-side" markdown="1">
<h2>연구 관심사</h2>
<div class="tag-pills">
<span class="pill">공공·비영리 조직 관리</span>
<span class="pill">시민 참여와 협동생산</span>
<span class="pill">자원봉사자 관리와 유지</span>
<span class="pill">정부 투명성과 책무성</span>
</div>
</aside>
</div>
<section class="home-broad" markdown="1">
<h2>연구 외 활동</h2>
<p class="side-note">공공 서비스가 지닌 변화의 힘을 믿으며, 지역사회에 실질적인 변화를 만들고자 합니다.</p>
<div class="broad-row">
<p class="news-sub">취미</p>
<div class="tag-pills">
<span class="pill alt">💃 라틴 댄스</span>
<span class="pill alt">🏄 서핑</span>
<span class="pill alt">🏃 조깅</span>
<span class="pill alt">📷 사진</span>
<span class="pill alt">✏️ 스케치</span>
</div>
</div>
<div class="broad-row">
<p class="news-sub">배우고 있는 언어</p>
<div class="tag-pills">
<span class="pill alt">🇩🇪 독일어</span>
<span class="pill alt">🇧🇷 브라질 포르투갈어</span>
</div>
</div>
</section>
</div>
