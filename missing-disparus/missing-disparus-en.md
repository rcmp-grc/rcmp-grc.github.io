---
layout: default
theme: missing
title: Canada's Missing
date_modified: 2026-10-06
lang: en
lang_url: missing-disparus-fr.html
---
<style>
:root {
  --rcmp-red: #b50315;
  --rcmp-red-dark: #82373e;
  --rcmp-gold: #bea468;
  --rcmp-gold-warn: #ecb731;
  --rcmp-yellow: #f5d000;
  --rcmp-black: #0b0c0c;
  --rcmp-grey-dk: #505a5f;
  --rcmp-grey-md: #b1b4b6;
  --rcmp-grey-lt: #f3f2f1;
  --rcmp-white: #fff;
  --rcmp-focus: #fd0;
}

/* General */

.hero,
.intro,
.featured,
.focus {
  box-sizing: border-box;
}

.hero *,
.intro *,
.featured *,
.focus * {
  box-sizing: border-box;
}

.hero a:focus-visible,
.intro a:focus-visible,
.featured a:focus-visible,
.featured button:focus-visible,
.focus a:focus-visible,
.carousel-viewport:focus-visible {
  outline: 3px solid var(--rcmp-focus);
  outline-offset: 3px;
}

/* Hero */

.hero {
  position: relative;
  width: 100%;
  height: 450px;
  overflow: hidden;
  background: var(--rcmp-black);
}

.hero > img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-overlay {
  position: absolute;
  right: 0;
  bottom: 0;
  left: 0;

  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 30px;

  min-height: 166px;
  padding: 30px max(24px, calc((100% - 1170px) / 2));

  background: rgba(11, 12, 12, 0.85);
  border-bottom: 8px solid var(--rcmp-red-dark);
  color: var(--rcmp-white);
}

.hero-overlay h2 {
  margin: 0;
  color: var(--rcmp-white);
  font-weight: 700;
  line-height: 1.3;
}

.hero-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  flex: 0 0 234px;
  min-height: 48px;
  padding: 10px 16px;

  background: var(--rcmp-red-dark);
  border-radius: 6px;

  color: var(--rcmp-white);
  font-size: 20px;
  font-weight: 600;
  line-height: 1.4;
  text-align: center;
  text-decoration: none;

  transition: background-color 160ms ease;
}

.hero-button:hover,
.hero-button:focus {
  background: #5e242a;
  color: var(--rcmp-white);
  text-decoration: underline;
}

/* Introduction */

.intro {
  padding-top: 34px;
  padding-bottom: 38px;
}

.intro-copy p {
  margin-bottom: 14px;
  line-height: 1.5;
}

.intro a,
.topics a {
  color: #1f497a;
  text-decoration: underline;
}

.intro a:hover,
.topics a:hover {
  text-decoration-thickness: 2px;
}

/* Content warning */

.intro .alert-warning {
  margin-top: 30px;
  padding: 16px 20px;

  border: 0;
  border-left: 4px solid var(--rcmp-gold-warn);
  background: #fcf8e3;
  color: var(--rcmp-black);
}

.intro .alert-warning h3 {
  margin-top: 0;
  font-weight: 700;
}

.intro .alert-warning p {
  margin-bottom: 0;
  line-height: 1.5;
}

/* Current topics */

.topics h3 {
  margin-top: 0;
  margin-bottom: 20px;
  font-weight: 700;
}

.topics ul {
  list-style: none;
  margin: 0;
  padding: 0;
}

.topics li {
  margin-bottom: 16px;
  line-height: 1.5;
}

/* Featured Cases */

.featured {
  padding: 34px 0 40px;
  border-top: 4px solid var(--rcmp-red-dark);
  border-bottom: 4px solid var(--rcmp-red-dark);
  background: var(--rcmp-grey-lt);
}

.featured h2 {
  margin: 0 0 28px;
}

/* Carousel */

.carousel-viewport {
  width: 100%;
  overflow: hidden;
  padding: 8px 2px 16px;
}

.case-track {
  display: flex;
  align-items: stretch;
  gap: 30px;

  transition: transform 220ms ease;
  will-change: transform;
}

/* Case cards */

.case-card {
  position: relative;

  flex: 0 0 348px;
  min-width: 0;
  min-height: 610px;

  padding: 36px 24px 28px;

  border: 1px solid var(--rcmp-grey-dk);
  background: var(--rcmp-white);

  transition:
    border-color 160ms ease,
    box-shadow 160ms ease;
}

.case-card:hover,
.case-card:focus-within {
  border-color: var(--rcmp-red-dark);
  box-shadow: 0 8px 18px rgba(11, 12, 12, 0.15);
}

/* Case badges */

.case-badge {
  position: absolute;
  z-index: 1;
  top: -1px;
  left: -1px;

  max-width: calc(100% + 2px);
  padding: 4px 20px;

  background: var(--rcmp-red-dark);
  color: var(--rcmp-white);

  font-weight: 700;
  font-size: 15px;
  line-height: 1.4;
}

/* Case images */

.case-image {
  display: flex;
  align-items: center;
  justify-content: center;

  width: 100%;
  aspect-ratio: 1;

  overflow: hidden;
  background: #e8e8e8;
}

.case-image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.case-image-placeholder {
  padding: 20px;
  border: 1px solid var(--rcmp-grey-md);
  color: var(--rcmp-grey-dk);
  text-align: center;
}

/* Case names */

.case-name {
  margin: 24px 0 16px;

  font-size: 21px;
  font-weight: 700;
  line-height: 1.4;
  overflow-wrap: anywhere;
}

.case-name a {
  color: #1f497a;
  text-decoration: underline;
}

.case-name a:hover {
  text-decoration-thickness: 2px;
}

/* Case details */

.case-details {
  display: flex;
  flex-direction: column;
  gap: 12px;

  margin: 0;
}

.case-details > div {
  display: block;
  line-height: 1.5;
}

.case-details dt {
  margin: 0;
  font-weight: 700;
}

.case-details dd {
  margin: 2px 0 0;
  color: #333;
}

/* Carousel controls */

.carousel-controls {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;

  padding-top: 24px;
}

.carousel-controls button {
  display: flex;
  align-items: center;
  justify-content: center;

  width: 60px;
  height: 60px;
  flex-shrink: 0;

  border: 2px solid var(--rcmp-black);
  border-radius: 50%;
  background: var(--rcmp-white);

  color: var(--rcmp-black);
  font-size: 28px;
  cursor: pointer;

  transition: background-color 150ms ease;
}

.carousel-controls button:hover:not(:disabled) {
  background: #e6e3df;
}

.carousel-controls button:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}

#carousel-status {
  margin: 0;
  font-weight: 700;
  text-align: center;
}

/* Focus on */

.focus {
  padding-top: 34px;
  padding-bottom: 60px;
}

.focus h2 {
  margin: 0 0 32px;
}

.focus-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 42px 30px;
}

.focus-grid h3 {
  margin: 0;

  color: #1f497a;
  font-size: 21px;
  font-weight: 700;
  line-height: 1.4;
}

.focus-grid ul {
  margin: 15px 0 0;
  padding-left: 24px;

  list-style: disc;
  line-height: 1.5;
}

.focus-grid li {
  margin-bottom: 8px;
}

/* Tablet */

@media (max-width: 991px) {
  .hero {
    height: 410px;
  }

  .hero-overlay {
    padding: 24px;
  }

  .case-track {
    gap: 20px;
  }

  .case-card {
    flex-basis: 320px;
  }

  .focus-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* Mobile */

@media (max-width: 767px) {
  .hero {
    height: auto;
    overflow: visible;
  }

  .hero > img {
    height: 260px;
    object-fit: cover;
  }

  .hero-overlay {
    position: relative;
    inset: auto;

    flex-direction: column;
    align-items: stretch;
    gap: 20px;

    padding: 24px 16px;
  }

  .hero-overlay h2 {
    font-size: 25px;
  }

  .hero-button {
    flex: 0 0 auto;
    width: 100%;
    font-size: 18px;
  }

  .intro {
    padding-top: 24px;
    padding-bottom: 30px;
  }

  .topics {
    margin-top: 30px;
  }

  .featured {
    padding-top: 28px;
  }

  .case-track {
    gap: 16px;
  }

  .case-card {
    flex-basis: min(348px, calc(100vw - 40px));
    min-height: 0;
    padding: 36px 20px 24px;
  }

  .case-name {
    font-size: 19px;
  }

  .carousel-controls button {
    width: 50px;
    height: 50px;
  }

  .focus-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
}

/* Reduced motion */

@media (prefers-reduced-motion: reduce) {
  .case-track,
  .case-card,
  .hero-button,
  .carousel-controls button {
    transition: none;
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

<div class="container">

  <div class="row">

    <section class="intro">

      <div class="col-md-8 mrgn-tp-lg">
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
  </div>
</div>

<section class="featured">

  <div class="page-width">
    <h2>Featured Cases</h2>

    <div class="carousel-viewport">

      <div class="case-track">
        <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
          <span class="case-badge">Missing person</span>

          <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
          <h4><a href="{item.href}">AINSLIE LAFRAMBOISE, Bonnie Shirley</a></h4>
          <dl class="case-details">

            <div>
              <dt>Born</dt>
              <dd>October 29, 1942</dd>
            </div>

            <div>
              <dt>Missing since</dt>
              <dd>November 4, 1995</dd>
            </div>

            <div>
              <dt>Missing from</dt>
              <dd>Kuuchisinivamiskahikan, QC</dd>
            </div>
          </dl>
        </article>
        <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
        <span class="case-badge">Missing child</span>

        <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
        <h4><a href="{item.href}">KASPRICK, Lori Lee</a></h4>
        <dl class="case-details">

          <div>
            <dt>Born</dt>
            <dd>1961</dd>
          </div>

          <div>
            <dt>Missing since</dt>
            <dd>September 1, 1976</dd>
          </div>

          <div>
            <dt>Missing from</dt>
            <dd>Mundare, Alberta</dd>
          </div>
        </dl>
        </article>
                <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
        <span class="case-badge">Unidentified remains</span>

        <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
        <h4><a href="{item.href}">Male, 50 to 65</a></h4>
        <dl class="case-details">

          <div>
            <dt>Discovered on</dt>
            <dd>May 2, 1980</dd>
          </div>

          <div>
            <dt>Discovered at</dt>
            <dd>Mission, British Columbia</dd>
          </div>

        </dl>
        </article>
        <article class="case-card {selected ? &quot;case-card-selected&quot; : &quot;&quot;}" tabindex="0">
          <span class="case-badge">Missing person</span>

          <div class="case-image"><img class="{item.imageClass}" src="https://via.placeholder.com/300x300" alt=""></div>
          <h4><a href="{item.href}">SALAMANDYK, Patricia Janice</a></h4>
          <dl class="case-details">

            <div>
              <dt>Born</dt>
              <dd>1955</dd>
            </div>

            <div>
              <dt>Missing since</dt>
              <dd>June 1, 1972</dd>
            </div>

            <div>
              <dt>Missing from</dt>
              <dd>Spruce Grove, Parkland County, Alberta</dd>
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

<!-- Focus on -->
<section class="focus container" aria-labelledby="focus-title">

  <h2 id="focus-title">Focus on</h2>

  <div class="row wb-eqht-grd">

    <div class="col-md-4">
      <h3><a href="#">Search current cases</a></h3>
      <ul>
        <li>Missing children</li>
        <li>Missing adults</li>
        <li>Unidentified remains</li>
        <li>Associated persons</li>
        <li>Search all cases</li>
      </ul>
    </div>

    <div class="col-md-4">
      <h3><a href="#">Reporting</a></h3>
      <ul>
        <li>Report a missing person or unidentified remains</li>
        <li>Report a sighting of a missing person</li>
        <li>Submit a tip</li>
      </ul>
    </div>

    <div class="col-md-4">
      <h3><a href="#">Specialized services</a></h3>
      <ul>
        <li>Computer photo age progression</li>
        <li>Travel reunification services</li>
        <li>Facial approximation</li>
      </ul>
    </div>

    <div class="col-md-4">
      <h3><a href="#">Partnerships</a></h3>
      <ul>
        <li>AMBER Alert</li>
        <li>Our Missing Children</li>
        <li>Canadian Benefit for Parents of Young Victims of Crime</li>
        <li>Identified Programs</li>
        <li>International Partners</li>
      </ul>
    </div>

  </div>
</section>