---
layout: default
theme: missing
title: Canada's Missing
date_modified: 2026-10-06
lang: en
lang_url: missing-disparus-fr.html
---
<style>
    @import "tailwindcss";
    
    @font-face {
      font-family: "Lato:Bold";
      src: url("https://static.figma.com/font/Lato-Bold_1") format("woff2");
      font-style: normal;
      font-weight: 700;
    }
    
    @font-face {
      font-family: "Noto Sans:Bold";
      src: url("https://static.figma.com/font/NotoSans-VF_3") format("woff2");
      font-style: normal;
      font-weight: 700;
    }
    
    @font-face {
      font-family: "Noto Sans:Display Bold";
      src: url("https://static.figma.com/font/NotoSans-VF_3") format("woff2");
      font-style: normal;
      font-weight: 700;
    }
    
    @font-face {
      font-family: "Noto Sans:Display Regular";
      src: url("https://static.figma.com/font/NotoSans-VF_3") format("woff2");
      font-style: normal;
      font-weight: 400;
    }
    
    @font-face {
      font-family: "Noto Sans:Medium";
      src: url("https://static.figma.com/font/NotoSans-VF_3") format("woff2");
      font-style: normal;
      font-weight: 500;
    }
    
    @font-face {
      font-family: "Noto Sans:Regular";
      src: url("https://static.figma.com/font/NotoSans-VF_3") format("woff2");
      font-style: normal;
      font-weight: 400;
    }
    
 :root {
  --rcmp-red: #b50315;
  --rcmp-gold: #ecb731;
  --rcmp-black: #0b0c0c;
  --rcmp-grey-light: #f3f2f1;
  --rcmp-grey-medium: #d8d8d8;
  --rcmp-white: #ffffff;
  --hero-start: #1f2c40;
  --hero-end: #404f6a;
  --missing-blue-light: #e1e7f2;
  --missing-blue-medium: #b1bbcc;
 }
    
    @layer base {
      html {
        scroll-behavior: smooth;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
      }
    
      body {
        min-width: 320px;
      }
    
      a {
        color: inherit;
      }
    
      :where(a, button, [role="button"]):focus-visible {
        outline: 3px solid #ecb731;
        outline-offset: 3px;
      }
    
      @media (prefers-reduced-motion: reduce) {
        *,
        *::before,
        *::after {
          animation-duration: 0.01ms !important;
          animation-iteration-count: 1 !important;
          scroll-behavior: auto !important;
          transition-duration: 0.01ms !important;
        }
      }
    }
    
    .page-width {
      width: min(1190px, calc(100% - 48px));
      margin-inline: auto;
    }
    
    .page-header {
      border-top: 10px solid #82373e;
      padding: 70px max(24px, calc((100% - 1190px) / 2)) 42px;
    }
    
    .page-header h1 {
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-size: 50px;
      font-weight: 700;
      line-height: 1.25;
      letter-spacing: -1px;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .page-header p {
      margin-top: 12px;
      letter-spacing: -0.36px;
    }
    
    .hero {
      position: relative;
      height: 450px;
      overflow: hidden;
    }
    
    .hero > img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    
    .hero-overlay {
      position: absolute;
      inset: auto 0 0;
      min-height: 166px;
      border-bottom: 8px solid #82373e;
      background: rgb(11 12 12 / 80%);
      color: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 30px;
      padding: 32px max(8%, calc((100% - 1190px) / 2));
    }
    
    .hero h2,
    .featured h2,
    .focus h2 {
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-size: 29px;
      font-weight: 700;
      line-height: 29px;
      letter-spacing: -0.58px;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .hero-button {
      flex: 0 0 234px;
      border-radius: 6px;
      background: #82373e;
      padding: 10px 16px;
      color: white;
      text-align: center;
      text-decoration: none;
      font-family: "Noto Sans:Medium", Arial, sans-serif;
      font-size: 20px;
      font-weight: 500;
      line-height: 28px;
      font-variation-settings: "CTGR" 0, "wdth" 100;
      transition: background-color 160ms ease, transform 160ms ease;
    }
    
    .hero-button:hover {
      background: #5e242a;
      transform: translateY(-2px);
    }
    
    .intro {
      display: grid;
      grid-template-columns: 2fr 1fr;
      gap: 30px;
      padding-block: 34px 38px;
      letter-spacing: -0.36px;
    }
    
    .intro-copy > p {
      margin-bottom: 12px;
      line-height: 1.4;
    }
    
    .intro a,
    .topics a {
      text-decoration: underline;
    }
    
    .warning {
      border-left: 4px solid #ecb731;
      margin-top: 52px;
      padding: 16px 20px;
    }
    
    .warning h3,
    .topics h3 {
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-weight: 700;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .warning h3 {
      font-size: 19px;
      line-height: 30px;
      letter-spacing: -0.38px;
    }
    
    .warning p {
      line-height: 1.35;
    }
    
    .topics {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 15px;
    }
    
    .topics h3 {
      font-size: 21.9px;
      line-height: 30px;
      letter-spacing: -0.438px;
    }
    
    .featured {
      border-block: 4px solid #82373e;
      background: #f3f2f1;
      padding: 28px 0 34px;
    }
    
    .featured h2 {
      margin-bottom: 24px;
    }
    
    .carousel-viewport {
      overflow: hidden;
      padding: 8px 2px;
    }
    
    .case-track {
      display: flex;
      gap: 30px;
      transition: transform 220ms ease;
    }
    
    .case-card {
      position: relative;
      flex: 0 0 348px;
      min-height: 750px;
      border: 1px solid #8c8c8c;
      background: #fff;
      padding: 36px 24px;
      cursor: pointer;
      transition: border-color 160ms ease, box-shadow 160ms ease, transform 160ms ease;
    }
    
    .case-card:hover,
    .case-card:focus {
      border-color: #82373e;
      box-shadow: 0 8px 18px rgb(11 12 12 / 15%);
      transform: translateY(-3px);
      outline: none;
    }
    
    .case-card-selected {
      border: 3px solid #82373e;
      padding: 34px 22px;
    }
    
    .case-badge {
      position: absolute;
      z-index: 1;
      top: -1px;
      left: -1px;
      background: #82373e;
      color: white;
      padding: 0 32px;
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-weight: 700;
      line-height: 28px;
      white-space: nowrap;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .case-image {
      aspect-ratio: 1;
      overflow: hidden;
      background: #f1f2f3;
    }
    
    .case-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    
    .case-image .portrait-bonnie,
    .case-image .portrait-patricia {
      height: 143.13%;
      object-position: center 8%;
      transform: translateY(-7.8%);
    }
    
    .case-image .portrait-lori {
      width: 109.5%;
      height: 156.7%;
      transform: translate(-5.2%, -0.2%);
    }
    
    .case-name {
      display: block;
      margin-top: 24px;
      color: #1f497a;
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-size: 21.9px;
      font-weight: 700;
      line-height: 30px;
      letter-spacing: -0.438px;
      text-decoration: underline;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .case-details {
      display: flex;
      flex-direction: column;
      gap: 30px;
      margin-top: 20px;
    }
    
    .case-details dt {
      display: flex;
      align-items: flex-end;
      gap: 10px;
    }
    
    .case-details dt img {
      width: 25px;
      height: 25px;
      object-fit: cover;
    }
    
    .case-details strong {
      font-family: "Noto Sans:Display Bold", Arial, sans-serif;
      font-weight: 700;
      line-height: 18px;
      letter-spacing: -0.36px;
      font-variation-settings: "CTGR" 100, "wdth" 100;
    }
    
    .case-details dd {
      margin-top: 10px;
      color: #333;
      line-height: 1.25;
      letter-spacing: -0.36px;
    }
    
    .carousel-controls {
      display: flex;
      justify-content: space-between;
      padding: 32px 0 0;
    }
    
    .carousel-controls button {
      display: grid;
      place-items: center;
      width: 70px;
      height: 70px;
      border: 2px solid #151515;
      border-radius: 50%;
      background: white;
      cursor: pointer;
      transition: background-color 150ms ease;
    }
    
    .carousel-controls button:hover:not(:disabled) {
      background: #e6e3df;
    }
    
    .carousel-controls button:disabled {
      opacity: 0.35;
      cursor: default;
    }
    
    .carousel-controls img {
      width: auto;
      height: auto;
    }
    
    .focus {
      min-height: 591px;
      padding-block: 34px 60px;
    }
    
    .focus h2 {
      margin-bottom: 32px;
    }
    
    .focus-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 42px 30px;
      padding: 0 10px;
    }
    
    .focus-grid a {
      color: #1f497a;
      font-family: "Noto Sans:Bold", Arial, sans-serif;
      font-size: 21.9px;
      font-weight: 700;
      line-height: 30px;
      letter-spacing: -0.438px;
      text-decoration: underline;
      font-variation-settings: "CTGR" 0, "wdth" 100;
    }
    
    .focus-grid ul {
      margin-top: 15px;
      padding-left: 27px;
      list-style: disc;
      line-height: 1.35;
      letter-spacing: -0.36px;
    }
    
    footer {
      overflow: hidden;
      background: #0b0c0c;
    }
    
    footer img {
      display: block;
      width: 100%;
      min-height: 300px;
      object-fit: cover;
      object-position: top center;
    }
    
    @media (max-width: 900px) {
      .page-header {
        padding-top: 48px;
      }
    
      .hero {
        height: 410px;
      }
    
      .intro {
        grid-template-columns: 1fr;
      }
    
      .warning {
        margin-top: 34px;
      }
    
      .focus-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }
    
    @media (max-width: 620px) {
      :root {
        font-size: 16px;
      }
    
      .page-width {
        width: min(100% - 32px, 1190px);
      }
    
      .page-header {
        padding: 34px 16px 28px;
      }
    
      .page-header h1 {
        font-size: 36px;
      }
    
      .hero {
        height: 430px;
      }
    
      .hero-overlay {
        align-items: flex-start;
        flex-direction: column;
        padding: 24px 16px;
      }
    
      .hero h2,
      .featured h2,
      .focus h2 {
        font-size: 25px;
      }
    
      .hero-button {
        flex-basis: auto;
        width: 100%;
      }
    
      .case-track {
        gap: 16px;
      }
    
      .case-card {
        flex-basis: min(348px, calc(100vw - 36px));
      }
    
      .focus-grid {
        grid-template-columns: 1fr;
      }
    
      footer img {
        width: auto;
        height: 300px;
        max-width: none;
      }
    }
</style>


<!-- CaseCard -->
<!--<article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
  <span class="case-badge">{item.badge}</span>
  <div class="case-image"><img class="{item.imageClass}" src="{item.image}" alt=""></div>
  <a class="case-name" href="{item.href}">{item.name}</a>
  <dl class="case-details">
    <div>
      <dt>
        <img src="/assets/{iconFiles[detail.icon as keyof typeof iconFiles]}" alt=""><strong>{detail.label}</strong>
      </dt>
      <dd>{detail.value}</dd>
    </div>
  </dl>
</article>
-->

<!-- App -->

  <section class="hero" aria-labelledby="campaign-title">
    <img src="runaway-prevention-banner.png" alt="">
    <div class="hero-overlay">
      <h2 id="campaign-title">November is Runaway Prevention Month</h2>
      <a class="hero-button" href="https://canadasmissing.ca/pubs/2024/runaways-fugueurs-eng.htm" target="_blank" rel="noreferrer">Learn more</a>
    </div>
  </section>
  <section>
    <div class="col-md-8">
      <p>
        The <a href="https://canadasmissing.ca/about-ausujet/index-eng.htm">National Centre for Missing Persons and Unidentified Remains</a> (NCMPUR) of the Royal Canadian Mounted Police (RCMP) is Canada&apos;s national centre that assists law enforcement, medical examiners and chief coroners with missing persons and unidentified remains investigations across the country.
      </p>
      <p>This website features profiles of missing persons and unidentified remains that have been published at the request of the primary investigator from either police, coroner or medical examiner agency. The lead investigator determines when and whether to publish a case.</p>
      <p>This website does not include a listing of profiles for all missing persons and unidentified remains in Canada.</p>
      <p>This site provides descriptions and images of missing persons, along with details about where they were last seen.</p>
      <p>Please review the cases and learn how to submit a tip. Investigators review every tip that comes in, and even a small detail could be the key to bringing another child home.</p>
      <section class="alert alert-warning">
        <h3>Content warning</h3>
        <p>Images and information contained in this website may be disturbing to some viewers. Reasonable effort has been made to present cases of unidentified remains in a way that is not offensive or uncomfortable for the viewer or disrespectful of the deceased.</p>
      </section>
    </div>
    <div class="col-md-4">
      <h3>Current topics</h3>
      <a href="https://canadasmissing.ca/pubs/2024/runaways-fugueurs-eng.htm">Exploring the Phenomenon of Reported Runaways in Canada 2015 to 2021</a><a href="https://canadasmissing.ca/pubs/index-eng.htm">Statistics - Fast Fact Sheet</a><a href="https://www.youtube.com/watch?v=zaqoHtMAniA">Video: About the National Centre for Missing Persons and Unidentified Remains</a>
    </div>
  </section>
  <section class="featured" aria-labelledby="featured-title">
    <div class="page-width">
      <h2 id="featured-title">Featured Cases</h2>
      <div class="carousel-viewport">
        <div class="case-track">
          <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
            <span class="case-badge">Missing Person</span>
            <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
            <a class="case-name" href="{item.href}">AINSLIE LAFRAMBOISE, Bonnie Shirley</a>
            <dl class="case-details">
              <div>
                <ul>
                  <li><strong>Born</strong> October 29, 1942</li>
                  <li><strong>Missing since</strong> November 4, 1995</li>
                  <li><strong>Missing from</strong> Kuuchisinivamiskahikan, QC</li>
                </ul>
              </div>
            </dl>
          </article>
          <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
            <span class="case-badge">Missing Child</span>
            <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
            <a class="case-name" href="{item.href}">{item.name}</a>
            <dl class="case-details">
              <div>
                <dt>
                  <img src="/assets/{iconFiles[detail.icon as keyof typeof iconFiles]}" alt=""><strong>{detail.label}</strong>
                </dt>
                <dd>{detail.value}</dd>
              </div>
            </dl>
          </article>
        </div>
      </div>
      <div class="carousel-controls">
        <button aria-label="Show previous case"><img src="/assets/37e284ad5258eab9.svg" alt=""></button><button aria-label="Show next case"><img src="/assets/3afa78c1e5a0e4f6.svg" alt=""></button>
      </div>
    </div>
  </section>
  <section class="focus page-width" aria-labelledby="focus-title">
    <h2 id="focus-title">Focus on</h2>
    <div class="focus-grid">
      <div>
        <a href="#">Search current cases</a>
        <ul>
          <li>Missing children</li>
          <li>Missing adults</li>
          <li>Unidentified remains</li>
          <li>Associated persons</li>
          <li>Search all cases</li>
        </ul>
      </div>
    </div>
  </section>
