---

layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /Resume_Han_(Rachel)_QIU.pdf
---

{% include base_path %}

<style>
  .cv-hero { margin: 0 0 1.75rem 0; }
  .cv-hero h1 { margin: 0 0 .35rem 0; font-size: 2rem; }
  .cv-sub { margin: 0 0 1.1rem 0; color: var(--text-secondary, #555); font-size: 1.02rem; }
  .cv-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; margin: 0 0 .8rem 0; }
  .cv-btn, .cv-btn:visited {
    display: inline-block; background: var(--accent, #5a7cd8);
    color: #fff !important; text-decoration: none !important;
    padding: 11px 20px; border-radius: 8px;
    font-weight: 600; font-size: 15px;
  }
  .cv-btn:hover, .cv-btn:focus { background: #3f5fc0; color: #fff !important; text-decoration: none !important; opacity: 1; }
  .cv-desc { color: var(--text-secondary, #555); font-size: .95rem; margin: 0; }
  .cv-dl { color: var(--text-secondary, #888); font-size: .85rem; }
  .cv-preview-head { margin: 2rem 0 .8rem 0; font-size: 1.15rem; }
  .cv-frame-wrap { border: 1px solid var(--border-subtle, #e2e8f0); border-radius: 10px; overflow: hidden; background: var(--bg-raised, #fff); }
  .cv-frame { display: block; width: 100%; height: 1100px; border: 0; }
  .cv-mobile-note { display: none; }
  @media (max-width: 767px) {
    .cv-frame-wrap { display: none; }
    .cv-mobile-note {
      display: flex; align-items: center; gap: 10px;
      border: 1px dashed var(--accent, #5a7cd8); border-radius: 10px;
      padding: 14px 16px; color: var(--text-secondary, #555); font-size: .95rem;
    }
  }
  .cv-open-link { display: inline-block; margin-top: .6rem; font-size: .88rem; }
</style>

<div class="cv-hero">
  <h1>Curriculum Vitae</h1>
  <p class="cv-sub"><span data-lang="en">Han (Rachel) Qiu · Ph.D. Student in Public Administration · Zhejiang University</span><span data-lang="zh">邱涵 · 浙江大学公共管理专业博士研究生</span><span data-lang="ko">한치우 · 저장대학교 공공관리학 박사과정</span></p>
  <div class="cv-actions">
    <a class="cv-btn" href="{{ '/files/CV_HanQiu.pdf' | absolute_url }}" target="_blank" rel="noopener"><span data-lang="en">📄 Download Full CV (PDF)</span><span data-lang="zh">📄 下载完整简历（PDF）</span><span data-lang="ko">📄 전체 이력서 다운로드 (PDF)</span></a>
    <span class="cv-dl" id="cv-dl"><span data-lang="en" class="dl-en">↓ 0 downloads</span><span data-lang="zh" class="dl-zh">↓ 下载 0 次</span><span data-lang="ko" class="dl-ko">↓ 다운로드 0회</span></span>
  </div>
  <p class="cv-desc"><span data-lang="en">Complete academic background, publications, research experience, and conference presentations.</span><span data-lang="zh">完整学术背景、发表论文、研究经历与会议报告。</span><span data-lang="ko">학력 배경, 논문, 연구 경력 및 학술 발표를 포함한 전체 이력서입니다.</span></p>
</div>

<h2 class="cv-preview-head"><span data-lang="en">CV Preview</span><span data-lang="zh">简历预览</span><span data-lang="ko">이력서 미리보기</span></h2>
<div class="cv-frame-wrap">
  <iframe class="cv-frame" src="{{ '/files/CV_HanQiu.pdf' | absolute_url }}#view=FitH" title="CV PDF Preview"></iframe>
</div>
<div class="cv-mobile-note">
  <span>📱</span>
  <span><span data-lang="en">On mobile? Tap the download button above to view the full CV.</span><span data-lang="zh">手机浏览？点击上方按钮下载并查看完整简历。</span><span data-lang="ko">모바일에서는 위의 다운로드 버튼을 눌러 전체 이력서를 확인하세요.</span></span>
</div>
<a class="cv-open-link" href="{{ '/files/CV_HanQiu.pdf' | absolute_url }}" target="_blank" rel="noopener"><span data-lang="en">Open PDF in a new tab ↗</span><span data-lang="zh">在新标签页打开 PDF ↗</span><span data-lang="ko">새 탭에서 PDF 열기 ↗</span></a>

<script>
(function(){
  var BASE = "https://abacus.jasoncameron.dev";
  var NS = "hanrachelqiu";
  var KEY = "cv-pdf"; /* same key as before: historical count is preserved */
  var en = document.querySelector("#cv-dl .dl-en");
  var zh = document.querySelector("#cv-dl .dl-zh");
  var ko = document.querySelector("#cv-dl .dl-ko");
  function render(n){
    if(en){ en.textContent = "↓ " + n + " downloads"; }
    if(zh){ zh.textContent = "↓ 下载 " + n + " 次"; }
    if(ko){ ko.textContent = "↓ 다운로드 " + n + "회"; }
  }
  fetch(BASE + "/get/" + NS + "/" + KEY).then(function(r){ return r.ok ? r.json() : null; }).then(function(d){ render(d && typeof d.value !== "undefined" ? d.value : 0); }).catch(function(){ render(0); });
  var link = document.querySelector(".cv-btn");
  if(link){ link.addEventListener("click", function(){ fetch(BASE + "/hit/" + NS + "/" + KEY).then(function(r){ return r.ok ? r.json() : null; }).then(function(d){ if(d && typeof d.value !== "undefined"){ render(d.value); } }).catch(function(){}); }); }
})();
</script>
