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
  .pill{background:rgba(47,93,80,.09);color:#2f5d50;border-radius:999px;padding:6px 14px;font-size:.85rem;font-weight:500}
  .pill.alt{background:#f3f0e8;color:#6b6b5f}
  .side-note{font-size:.9rem;color:#6b6b5f;margin:0 0 .9em}
  @media(max-width:860px){
  .home-hero,.home-cols{grid-template-columns:1fr}
  .hero-card{max-width:320px;margin:0 auto}
  .home-side{border-top:1px solid #e8e4dc;padding-top:1.5rem}
  }
  /* This sheet is included by the home page only. */
  #main > article.page {
    float:none; width:100%; max-width:1140px; margin:0 auto;
    padding:0; box-sizing:border-box;
  }
  #main .page__inner-wrap > header .page__title {display:none}
  #main .home-hero {grid-template-columns:clamp(246px,24%,280px) minmax(0,1fr);gap:clamp(28px,4vw,56px)}
  #main .home-hero, #main .home-cols {overflow-wrap:anywhere}
  #main .home-hero > *, #main .home-cols > * {min-width:0}
  #main .hero-card {width:100%;box-sizing:border-box;padding:24px 12px}
  #main .hero-card .hero-photo {width:156px;height:156px;margin:0 auto 18px;padding:0}
  #main .hero-links {font-size:14px;gap:10px}
  #main .hero-links a,#main .hero-intro p a {color:#246355;text-decoration:none}
  #main .home-hero a:hover {text-decoration:underline}
  #main .hero-card .hero-motto {font-size:15px;margin:20px 0 0}
  #main .hero-intro .hero-name {font:600 clamp(32px,3.5vw,46px)/1.2 Georgia,serif;margin:0 0 20px}
  #main .hero-zhname {font-size:.65em;white-space:nowrap}
  .hero-zhname ruby rt {font-size:.8em;font-weight:500}
  .hero-zhname ruby + ruby {margin-left:2px}
  #main .hero-intro p {font-size:17px;line-height:1.6;margin:0 0 14px}
  #main .hero-actions {margin:20px 0 0}
  #main .hero-actions a {font-size:16px}
  #main .home-cols {grid-template-columns:minmax(0,1.6fr) minmax(0,1fr)}
  #main .home-cols h2:first-child {margin-top:0}
  [data-theme="dark"] #main .hero-card, [data-theme="dark"] #main .pill {background:#202e32;border-color:#405455;color:#c9e7df}
  [data-theme="dark"] #main :is(.hero-links a,.hero-intro p a,.hero-zhname,.hero-motto,.side-note) {color:#b0dbcd}
  [data-theme="dark"] #main .btn-hero.ghost {color:#b0dbcd!important;border-color:#80b8a7}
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
</style>

<div data-lang="en" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> rachel.hanqiu@gmail.com</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCiD</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
</div>
<p class="hero-motto">"Dare to Dream, <br>Fearless in Adversity, <br>Embrace Passion."</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">Han (Rachel) Qiu <span class="hero-zhname"><ruby>邱<rt>Qiū</rt></ruby><ruby>涵<rt>Hán</rt></ruby></span></h1>
<p>Welcome! I am a Ph.D. student in Public Administration at the <a href="https://www.spa.zju.edu.cn/">School of Public Affairs</a>, <a href="https://www.zju.edu.cn/">Zhejiang University</a>, where I am fortunate to be advised by <a href="https://mypage.zju.edu.cn/en/0022142">Professor Zhongsheng Wu</a>.</p>
<p>I completed my M.A. in Public Administration at the <a href="https://spa.xmu.edu.cn/">School of Public Affairs</a>, <a href="https://www.xmu.edu.cn/">Xiamen University</a>, where I was fortunate to be guided by <a href="https://spa.xmu.edu.cn/info/1237/3095.htm">Professor Wenxuan Yu</a>.</p>
<p>I hold a B.S. degree in Public Service &amp; Public Policy from <a href="https://www.asu.edu/">Arizona State University</a> (2022) and a B.A. degree in Public Administration from <a href="https://www.hainanu.edu.cn/">Hainan University</a> (2022), where my advisor was <a href="https://haitc.hainanu.edu.cn/cslm/jzyg/szdw/xzgl.htm">Professor Haiying Lin</a>.</p>
<p>My research focuses on public and nonprofit management, citizen participation and collaborative governance, and government accountability and digital governance. I am particularly interested in how institutional arrangements, organizational practices, and policy interventions shape citizen engagement and public service delivery.</p>
<p>My work draws on behavioral public administration, survey and field experiments, and quantitative and computational methods. I welcome opportunities for international research collaboration and academic exchange.</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 View CV</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">Explore Research →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>🔥 Latest News</h2>

<span style="color: #888888;">**[DEC. 2026]**</span> 🏆 **Academic Achievement:** *Received the **Second Prize** in the AgentSociety Research Challenge on AI Social Scientists, hosted by Tsinghua University.*

<span style="color: #888888;">**[OCT. 2026]**</span> 🎤 **Academic Engagement:** *Presented the paper "To Share or to Enclose? National Policy Mixes and the Openness of AI Research in the AGI Transition" at the 2026 Annual Conference of the Asian Association for Public Administration (AAPA), Nanyang Technological University, Singapore.*

<span style="color: #888888;">**[2026]**</span> 📚 **Publication:** *Published "Vertical and Horizontal Accountability: Determinants of Government Transparency in China" in the **Asia Pacific Journal of Public Administration**.* >> [**DOI**](https://doi.org/10.1080/23276665.2026.2735397)

<span style="color: #888888;">**[JUL. 2026]**</span> 🎤 **Academic Engagement:** *Presented research on citizen mobilization and voluntary giving at the 2026 Annual Conference of the Chinese Sociological Association, Xi'an Jiaotong University, China.* >> [**Single vs. Multiple Agents**]({{ '/talks/2026-07-10-mobilization-entities' | absolute_url }}) >> [**Mobilized Giving and Voluntary Donation**]({{ '/talks/2026-07-10-mobilized-giving' | absolute_url }})

<details markdown="1">
<summary>Show more</summary>

<span style="color: #888888;">**[APR. 2026]**</span> 🎤 **Academic Engagement:** *Delighted to present at the IRSPM 2026 Conference in Perth, Australia.* >> [**Conference Details**]({{ '/talks/2026-04-08-irspm-coproduction' | absolute_url }})

<span style="color: #888888;">**[DEC. 2024]**</span> 📚 **Proud to be Invited to Review** AI & Public Affairs Education Article. Acknowledged as an 🌟 **“Excellent Reviewer”** 🌟. >> [**View Details**](https://www.webofscience.com/wos/author/record/LTM-0273-2024)

<span style="color: #888888;">**[NOV. 2024]**</span> 🎉 **Academic Achievement:** *My Research Paper Earns College Acclaim!* >> [**Read More**](https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw)

<span style="color: #888888;">**[MAY 2024]**</span> 🎤 **Academic Engagement:** *Delighted to be attending the 20th Cross-Strait and Hong Kong-Macao Public Administration Academic Seminar at the Chinese University of Hong Kong.* >> [**Conference Details**]({{ '/talks/2024-05-09-just-transition' | absolute_url }})

<span style="color: #888888;">**[APR. 2024]**</span> 🎤 **Academic Engagement:** *Thrilled to be participating in the International Conference on Comparative Public Policy at Tsinghua University, Beijing.* >> [**Conference Details**]({{ '/talks/2024-04-19-just-transition' | absolute_url }})

<span style="color: #888888;">**[DEC. 2023]**</span> 🚀 **Academic Milestone:** *Making My Debut at the International Academic Conference at HKUST, Featured in College Broadcast!* >> [**Conference Details**]({{ '/talks/2023-12-01-agile-governance' | absolute_url }}) >> [**Read More**](https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg)

<span style="color: #888888;">**[DEC. 2023]**</span> 🗨️ **Academic Salon:** *Delighted to Share My Research Insights within the College Community!* >> [**Read More**](https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw)

<span style="color: #888888;">**[May 2022]**</span> 🎓 **I've graduated!** *Summa Cum Laude Achievement with Heartfelt Thanks to My Supporters!* 🌟👩‍🎓>> [**View More**]({{ '/news-2022.html' | absolute_url }})

[View all news →]({{ '/year-archive/' | absolute_url }})

</details>
</section>
<aside class="home-side" markdown="1">
<h2>🎯 Research Interests</h2>
<div class="tag-pills">
<span class="pill">Public & Nonprofit Management</span>
<span class="pill">Citizen Participation & Collaborative Governance</span>
<span class="pill">Government Accountability & Digital Governance</span>
</div>
<h2>🌿 Beyond Academia</h2>
<p class="side-note">A firm believer in the transformative power of public service, committed to making a real difference in the community.</p>
<div class="tag-pills">
<span class="pill alt">💃 Latin Dance</span>
<span class="pill alt">🏄 Surfing</span>
<span class="pill alt">🏃 Running</span>
<span class="pill alt">📷 Photography</span>
<span class="pill alt">✏️ Sketching</span>
<span class="pill alt">🇩🇪 German</span>
<span class="pill alt">🇰🇷 Korean</span>
<span class="pill alt">🇯🇵 Japanese</span>
</div>
</aside>
</div>
</div>

<div data-lang="zh" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="邱涵 Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> rachel.hanqiu@gmail.com</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCiD</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
</div>
<p class="hero-motto">"敢于梦想，<br>无惧逆境，<br>拥抱热爱。"</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">邱涵 <span class="hero-zhname">Han (Rachel) Qiu</span></h1>
<p>你好！我是邱涵（Han Qiu），英文名 Rachel。现为<a href="https://www.zju.edu.cn/">浙江大学</a><a href="https://www.spa.zju.edu.cn/">公共管理学院</a>行政管理专业博士研究生，导师为<a href="https://mypage.zju.edu.cn/en/0022142">吴中盛教授</a>。</p>
<p>硕士阶段就读于<a href="https://www.xmu.edu.cn/">厦门大学</a><a href="https://spa.xmu.edu.cn/">公共管理学院</a>行政管理专业，导师为<a href="https://spa.xmu.edu.cn/info/1237/3095.htm">于文轩教授</a>。</p>
<p>2022 年获<a href="https://www.asu.edu/">亚利桑那州立大学</a>公共服务与公共政策理学学士与<a href="https://www.hainanu.edu.cn/">海南大学</a>行政管理文学学士；海南大学期间，导师为<a href="https://haitc.hainanu.edu.cn/cslm/jzyg/szdw/xzgl.htm">林海英教授</a>。</p>
<p>我的研究聚焦公共与非营利组织管理、公民参与与协同治理、政府问责与数字治理。我尤其关注制度安排、组织实践与政策干预如何塑造公民参与和公共服务供给。</p>
<p>我的研究路径结合了行为公共管理学、调查与田野实验，以及定量与计算方法。欢迎国际研究合作与学术交流的机会。</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 查看简历</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">了解研究 →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>🔥 最新动态</h2>

<span style="color: #888888;">**[2026年12月]**</span> 🏆 **学术成果：** *在清华大学主办的 AgentSociety Research Challenge on AI Social Scientists 挑战赛中荣获**二等奖**。*

<span style="color: #888888;">**[2026年10月]**</span> 🎤 **学术参与：** *在新加坡南洋理工大学举办的 2026 年亚洲公共行政学会（AAPA）年会上报告论文 "To Share or to Enclose? National Policy Mixes and the Openness of AI Research in the AGI Transition"。*

<span style="color: #888888;">**[2026年]**</span> 📚 **学术发表：** *论文《纵向与横向问责：中国政府透明度的决定因素》发表于 **Asia Pacific Journal of Public Administration**。* >> [**DOI**](https://doi.org/10.1080/23276665.2026.2735397)

<span style="color: #888888;">**[2026年7月]**</span> 🎤 **学术参与：** *在中国社会学会 2026 年会（西安交通大学）报告公民动员与自愿捐赠研究。* >> [**单主体 vs. 多主体**]({{ '/zh/talks/2026-07-10-mobilization-entities' | absolute_url }}) >> [**动员式捐赠与自愿捐赠**]({{ '/zh/talks/2026-07-10-mobilized-giving' | absolute_url }})

<details markdown="1">
<summary>显示更多</summary>

<span style="color: #888888;">**[2026年4月]**</span> 🎤 **学术参与：** *很高兴赴澳大利亚珀斯参加 IRSPM 2026 会议。* >> [**会议详情**]({{ '/zh/talks/2026-04-08-irspm-coproduction' | absolute_url }})

<span style="color: #888888;">**[2024年12月]**</span> 📚 **受邀担任审稿人** AI 与公共事务教育类文章。获评 🌟 **“优秀审稿人”** 🌟。>> [**查看详情**](https://www.webofscience.com/wos/author/record/LTM-0273-2024)

<span style="color: #888888;">**[2024年11月]**</span> 🎉 **学术成果：** *我的研究论文获得学院表彰！* >> [**了解更多**](https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw)

<span style="color: #888888;">**[2024年5月]**</span> 🎤 **学术参与：** *很高兴参加在香港中文大学举办的第二十届海峡两岸及港澳公共管理学术研讨会。* >> [**会议详情**]({{ '/talks/2024-05-09-just-transition' | absolute_url }})

<span style="color: #888888;">**[2024年4月]**</span> 🎤 **学术参与：** *很高兴参加在北京清华大学举办的国际比较公共政策会议。* >> [**会议详情**]({{ '/talks/2024-04-19-just-transition' | absolute_url }})

<span style="color: #888888;">**[2023年12月]**</span> 🚀 **学术里程碑：** *在香港科技大学国际学术会议首秀，并登上学院播报！* >> [**会议详情**]({{ '/talks/2023-12-01-agile-governance' | absolute_url }}) >> [**了解更多**](https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg)

<span style="color: #888888;">**[2023年12月]**</span> 🗨️ **学术沙龙：** *很高兴在学院社群内分享我的研究心得！* >> [**了解更多**](https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw)

<span style="color: #888888;">**[2022年5月]**</span> 🎓 **我毕业啦！** *以最优等荣誉毕业，衷心感谢一路支持我的人！* 🌟👩‍🎓>> [**查看更多**]({{ '/zh/news-2022.html' | absolute_url }})

[查看全部动态 →]({{ '/zh/year-archive/' | absolute_url }})

</details>
</section>
<aside class="home-side" markdown="1">
<h2>🎯 研究方向</h2>
<div class="tag-pills">
<span class="pill">公共与非营利组织管理</span>
<span class="pill">公民参与与协同治理</span>
<span class="pill">政府问责与数字治理</span>
</div>
<h2>🌿 学术之外</h2>
<p class="side-note">坚信公共服务的力量，希望为社群带来切实的改变。</p>
<div class="tag-pills">
<span class="pill alt">💃 拉丁舞</span>
<span class="pill alt">🏄 冲浪</span>
<span class="pill alt">🏃 跑步</span>
<span class="pill alt">📷 摄影</span>
<span class="pill alt">✏️ 速写</span>
<span class="pill alt">🇩🇪 德语</span>
<span class="pill alt">🇰🇷 韩语</span>
<span class="pill alt">🇯🇵 日语</span>
</div>
</aside>
</div>
</div>

<div data-lang="ko" markdown="1">
<div class="home-hero">
<aside class="hero-card">
<img class="hero-photo" src="{{ '/images/ID-photo.PNG' | absolute_url }}" alt="한치우 Han (Rachel) Qiu">
<div class="hero-links">
<a href="mailto:rachel.hanqiu@gmail.com"><i class="fas fa-envelope"></i> rachel.hanqiu@gmail.com</a>
<a href="https://orcid.org/0009-0005-3691-6226" target="_blank" rel="noopener"><i class="fab fa-orcid"></i> ORCiD</a>
<a href="https://www.linkedin.com/in/han-qiu-2b3793336/" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i> LinkedIn</a>
</div>
<p class="hero-motto">"꿈을 향해 도전하고, <br>역경을 두려워하지 않으며, <br>열정을 품습니다."</p>
</aside>
<div class="hero-intro">
<h1 class="hero-name">한치우 <span class="hero-zhname">邱涵 Han (Rachel) Qiu</span></h1>
<p>안녕하세요! 저는 한치우(邱涵, Han Qiu)라고 합니다. 영어 이름은 Rachel입니다. 현재 저장대학교(浙江大学) 공공관리대학(公共管理学院) 행정관리 전공 박사과정에 재학 중이며, 우중성(吴中盛) 교수의 지도를 받고 있습니다.</p>
<p>샤먼대학교(厦门大学) 공공관리대학에서 행정관리 석사 학위를 받았으며, 위원쉬안(于文轩) 교수의 지도를 받았습니다.</p>
<p>애리조나 주립대학교(Arizona State University, 2022)에서 공공서비스 및 공공정책 학사, 하이난대학교(海南大学, 2022)에서 행정관리 학사 학위를 받았으며, 지도교수는 린하이잉(林海英) 교수였습니다.</p>
<p>제 연구는 공공 및 비영리 조직 관리, 시민 참여와 협력 거버넌스, 정부 책무성과 디지털 거버넌스에 초점을 두고 있습니다. 특히 제도적 설계, 조직 관행, 정책 개입이 시민 참여와 공공서비스 제공에 어떤 영향을 미치는지에 큰 관심을 가지고 있습니다.</p>
<p>저의 연구는 행동 공공행정학, 설문 및 현장 실험, 그리고 정량적·계산적 방법론을 기반으로 합니다. 국제 연구 협력과 학술 교류의 기회를 언제든 환영합니다.</p>
<div class="hero-actions">
<a class="btn-hero" href="{{ '/cv/' | absolute_url }}">📄 이력서 보기</a>
<a class="btn-hero ghost" href="{{ '/experience/' | absolute_url }}">연구 알아보기 →</a>
</div>
</div>
</div>
<div class="home-cols">
<section class="home-news" markdown="1">
<h2>🔥 최신 소식</h2>

<span style="color: #888888;">**[2026년 12월]**</span> 🏆 **학술 성과:** *칭화대학교(清华大学) 주최 AgentSociety Research Challenge on AI Social Scientists에서 **2등상**을 수상했습니다.*

<span style="color: #888888;">**[2026년 10월]**</span> 🎤 **학술 활동:** *싱가포르 난양이공대학교(NTU)에서 열린 2026년 아시아공공행정학회(AAPA) 연례학술대회에서 논문 "To Share or to Enclose? National Policy Mixes and the Openness of AI Research in the AGI Transition"을 발표했습니다.*

<span style="color: #888888;">**[2026년]**</span> 📚 **논문 게재:** *논문 "Vertical and Horizontal Accountability: Determinants of Government Transparency in China"이 **Asia Pacific Journal of Public Administration**에 게재되었습니다.* >> [**DOI**](https://doi.org/10.1080/23276665.2026.2735397)

<span style="color: #888888;">**[2026년 7월]**</span> 🎤 **학술 활동:** *시안 교통대학교(西安交通大学)에서 열린 중국사회학회 2026 연례학술대회에서 시민 동원과 자발적 기부 연구를 발표했습니다.* >> [**단일 주체 대 다중 주체**]({{ '/talks/2026-07-10-mobilization-entities' | absolute_url }}) >> [**동원된 기부와 자발적 기부**]({{ '/talks/2026-07-10-mobilized-giving' | absolute_url }})

<details markdown="1">
<summary>더 보기</summary>

<span style="color: #888888;">**[2026년 4월]**</span> 🎤 **학술 활동:** *호주 퍼스에서 열린 IRSPM 2026 학술대회에서 발표하게 되어 기쁩니다.* >> [**학술대회 상세**]({{ '/talks/2026-04-08-irspm-coproduction' | absolute_url }})

<span style="color: #888888;">**[2024년 12월]**</span> 📚 **초청 심사위원:** *AI 및 공공행정 교육 관련 논문 초청 심사.* 🌟 **“우수 심사위원”** 🌟으로 선정되었습니다. >> [**상세 보기**](https://www.webofscience.com/wos/author/record/LTM-0273-2024)

<span style="color: #888888;">**[2024년 11월]**</span> 🎉 **학술 성과:** *제 연구 논문이 단과대학의 찬사를 받았습니다!* >> [**자세히 보기**](https://mp.weixin.qq.com/s/2TYL9l8GGay93hLLRQBzYw)

<span style="color: #888888;">**[2024년 5월]**</span> 🎤 **학술 활동:** *홍콩 중문대학교(香港中文大学)에서 열린 제20회 해협양안 및 홍콩·마카오 공공행정 학술세미나에 참석하게 되어 기쁩니다.* >> [**학술대회 상세**]({{ '/talks/2024-05-09-just-transition' | absolute_url }})

<span style="color: #888888;">**[2024년 4월]**</span> 🎤 **학술 활동:** *베이징 칭화대학교(清华大学)에서 열린 국제비교공공정책학회에 참여하게 되어 매우 기쁩니다.* >> [**학술대회 상세**]({{ '/talks/2024-04-19-just-transition' | absolute_url }})

<span style="color: #888888;">**[2023년 12월]**</span> 🚀 **학술 이정표:** *홍콩과기대학교(香港科技大学) 국제학술대회에서 첫 발표를 진행하고 단과대학 방송에 소개되었습니다!* >> [**학술대회 상세**]({{ '/talks/2023-12-01-agile-governance' | absolute_url }}) >> [**자세히 보기**](https://mp.weixin.qq.com/s/EuHTxNFZpdGGEOrvOj-RPg)

<span style="color: #888888;">**[2023년 12월]**</span> 🗨️ **학술 살롱:** *단과대학 커뮤니티 내에서 제 연구 통찰을 공유하게 되어 기쁩니다!* >> [**자세히 보기**](https://mp.weixin.qq.com/s/dn-2_kHyLDbNC0hQ042xEw)

<span style="color: #888888;">**[2022년 5월]**</span> 🎓 **졸업했습니다!** *최우등(Summa Cum Laude) 성적으로 졸업하며 저를 지지해 주신 분들께 진심으로 감사드립니다!* 🌟👩‍🎓>> [**더 보기**]({{ '/news-2022.html' | absolute_url }})

[모든 소식 보기 →]({{ '/year-archive/' | absolute_url }})

</details>
</section>
<aside class="home-side" markdown="1">
<h2>🎯 연구 관심사</h2>
<div class="tag-pills">
<span class="pill">공공·비영리 조직 관리</span>
<span class="pill">시민 참여와 협력 거버넌스</span>
<span class="pill">정부 책무성과 디지털 거버넌스</span>
</div>
<h2>🌿 연구 외 활동</h2>
<p class="side-note">공공 서비스가 지닌 변화의 힘을 믿으며, 지역사회에 실질적인 변화를 만들고자 합니다.</p>
<div class="tag-pills">
<span class="pill alt">💃 라틴 댄스</span>
<span class="pill alt">🏄 서핑</span>
<span class="pill alt">🏃 조깅</span>
<span class="pill alt">📷 사진</span>
<span class="pill alt">✏️ 스케치</span>
<span class="pill alt">🇩🇪 독일어</span>
<span class="pill alt">🇰🇷 한국어</span>
<span class="pill alt">🇯🇵 일본어</span>
</div>
</aside>
</div>
</div>
