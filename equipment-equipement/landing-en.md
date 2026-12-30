---
layout: default
title: SEG landing page
description: My page description
date_modified: 2026-12-30
lang: en
lang_url: landing-fr.html
author:
creator:
subject:
issued: 2026-12-30
custom_css: /assets/css/careers.css
---

<style>
  .news-card {
  position: relative;
  border: 1px solid var(--c-grey-border);
  background: var(--c-white);
  margin: 0 0 16px;
  overflow: hidden;
  width: 100%;
  max-width: none;
  box-sizing: border-box;
  display: block;
}
.news-card-body {
  padding: 16px 16px 0px 16px;
  border-top: 3px solid var(--rcmp-red);
}
.news-card-format-tag {
    position: absolute;
    top: 0;
    right: 0;
    font-size: 0.75rem;
    font-weight: 700;
    padding: 3px 10px;
    line-height: 1.4;
    letter-spacing: 0.03em;
    background: var(--rcmp-red);
    color: #ffffff;
    z-index: 3;
    height: 24px;
    display: flex;
    align-items: center;
}
	#news-filters {
	border: 1px solid var(--c-grey-border);	
	padding: 0;
	overflow: hidden;
	width: 100%;
}
	.news-filters-heading {	
	background: var(--rcmp-grey-lt);
	color: var(--c-black);
	font-weight: 700;
	padding: 10px 15px;
	margin: 0;
}
	#re-filters {
	border: 0;	
	margin-bottom: 0px;	
	padding: 0;
	width: 100%;
    overflow: hidden;
}
    #re-filters details {
    border-top: 1px solid var(--c-grey-border);
}	
	.re-select:focus {
	outline: 2px solid var(--rcmp-red);
	outline-offset: 0;	
}
    .re-input-text:focus {
    outline: 2px solid var(--rcmp-red);
    outline-offset: 0;	
}
    .checkbox input[type="checkbox"]:focus {
    outline: 2px solid var(--rcmp-red);
    outline-offset: 0;
}
    #news-sort-select:focus {
    outline: 2px solid var(--rcmp-red);
    outline-offset: 0;	
}	
	.form-controls:focus {
	outline: 2px solid var(--rcmp-red);
	outline-offset: 0;	
}
	.form-controls {
   width: 100%;
   padding: 6px 8px;
   border: 2px solid var(--c-black);
   border-radius: 0;
   background: var(--c-white);
   font-size: inherit;
   font-family: inherit;
   cursor: pointer;
   -webkit-appearance: none;
   appearance: none;
   background-repeat: no-repeat;
   background-position: right 10px center; 
   box-sizing: border-box;
}
   .input-group	{
   margin: 18px 12px;	   
}
   #news-count {
   display: flex;
   align-items: center;
   margin-bottom: 0;
}
 .btn-danger {
   padding-top: 12px;     
   padding-bottom: 11px;
   border-radius: 0;
}		
</style>
<p>This guide was developed to provide security staff and office managers in government institutions with prcatical advice on physical security equipment and measures required for the protection of assets.</p>
<div class="row mrgn-bttm-md">
  <div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Executive"><a href="https://rcmp-grc.github.io/equipment-equipement/protection-en.html">Protection of information</a></h2>
      <p>Locate equipment approved for storage, destruction, or transport and transmittal of protected information.</p>
    </section>
  </div>
	<div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Feeds"><a href="https://rcmp-grc.github.io/equipment-equipement/news-nouvelles-en.html">News and bulletins</a></h2>
      <p>Search all news and bulletins</p>
    </section>
  </div>
	<div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Feeds"><a href="https://rcmp-grc.github.io/equipment-equipement/guides-en.html">Guides</a></h2>
      <p>Background information of the security guides.</p>
    </section>
  </div>
</div>
<div class="row">
  <div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Media"><a href="https://rcmp-grc.github.io/equipment-equipement/procurement-en.html">Procurement</a></h2>
      <p>Information for procurement of security equipment items and for using the Supply Arrangement.</p>
    </section>
</div>
  <div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Media"><a href="https://rcmp-grc.github.io/equipment-equipement/test-en.html">Custom testing</a></h2>
      <p>Find information how to submit a custom testing request.</p>
    </section>
</div>
  <div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Media"><a href="#">Links</a></h2>
      <p>Find technical and other information on security standards and procurement.</p>
    </section>
</div>
</div>
<div class="row">
  <div class="col-md-4">
    <section class="gc-drmt">
      <h2 class="h5" data-emptytext="Media"><a href="#">Contact us</a></h2>
      <p>Contact information for Department Security Representatives and Security Equipment Coordinators.</p>
    </section>
</div>
</div>
<div class="row mrgn-tp-lg" id="re-page">
	<div class="col-md-3" id="re-sidebar">
	<h2 class="h6 news-filters-heading">Search</h2>	
    <aside aria-labelledby="news-filters-heading" id="news-filters"> 	 
    <label for="btngrp-search2" class="wb-inv">Search</label>
  <div class="input-group">
    <input type="text" class="form-controls" id="btngrp-search2" placeholder="Search news" />
    <span class="input-group-btn">
     <button class="btn btn-danger" type="submit"><span class="glyphicon-search glyphicon"></span></button>
    </span>
  </div>
		<div id="re-filters">
		<h2 class="h6 news-filters-heading">Filter by</h2>
		<p class="small mrgn-lft-md mrgn-tp-md">Select any of the following filters to narrow your search</p>	
	    <details class="wp-filter-group">
        <summary class="wp-filter-group-toggle"><i aria-hidden="true" class="fa-solid fa-chevron-down wp-filter-chevron"></i><span aria-level="3" class="wp-filter-summary-label" role="heading">Storage</span></summary>
		<fieldset>	
          <legend class="wb-inv">Storage</legend>
          <div class="checkbox">
            <label><input data-filter="category" type="checkbox" value="Assault"><span class="cb-text">List of storage equipment</span></label>
          </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="National security"><span class="cb-text">Storage equipment archived</span></label>
		  </div>
          <div class="checkbox">
            <label><input data-filter="category" type="checkbox" value="Break and Enter"><span class="cb-text">Selection table: utility padlocks</span></label>
          </div>
          <div class="checkbox">
            <label><input data-filter="category" type="checkbox" value="Disturbance"><span class="cb-text">Selection table: containers for valuables</span></label>
          </div>
			<div class="checkbox">
            <label><input data-filter="category" type="checkbox" value="Emergency"><span class="cb-text">Guide: Lock up requirements</span></label>
          </div>
          <div class="checkbox">
            <label><input data-filter="category" type="checkbox" value="Homicide"><span class="cb-text">Guide: mobile shelving retrofit (G1-028)</span></label>
          </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Human trafficking"><span class="cb-text">General info: types of security containers</span></label>
		  </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Illicit drugs"><span class="cb-text">General info: security containers</span></label>
		  </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Missing persons"><span class="cb-text">General info: padlocks</span></label>
		  </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Organized crime"><span class="cb-text">General info: combination locks</span></label>
		  </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Property damage"><span class="cb-text">General info: decommissioning security containers</span></label>
		  </div>
		  <div class="checkbox">
          <label><input data-filter="category" type="checkbox" value="Public interest"><span class="cb-text">General info: laptock locking cables</span></label>
		  </div>	
		</fieldset>
	  </details>
		<details class="wp-filter-group">
        <summary class="wp-filter-group-toggle">
           <i aria-hidden="true" class="fa-solid fa-chevron-down wp-filter-chevron"></i><span class="wp-filter-summary-label">Destruction</span>
        </summary>
			<fieldset>
          <legend class="wb-inv">Destruction</legend>
            <div class="checkbox">
            <label><input data-filter="destruction" type="checkbox" value="List of destruction equipment"><span class="cb-text">List of destruction equipment</span></label>
          </div>
				<div class="checkbox">
            <label><input data-filter="destruction" type="checkbox" value="Destruction equipment archived"><span class="cb-text">Destruction equipment archived</span></label>
          </div>
			<div class="checkbox">
            <label><input data-filter="destruction" type="checkbox" value="Destruction equipment selection guide"><span class="cb-text">Destruction equipment selection guide</span></label>
          </div>    
			</fieldset>
</details>
<details class="wp-filter-group">
        <summary class="wp-filter-group-toggle">
           <i aria-hidden="true" class="fa-solid fa-chevron-down wp-filter-chevron"></i><span class="wp-filter-summary-label">Transport and transmittal</span>
        </summary>
			<fieldset>
		    <legend class="wb-inv">Transport and transmittal</legend>
		<div class="checkbox">
            <label><input data-filter="transport and transmittal" type="checkbox" value="List of equipment<"><span class="cb-text">List of equipment</span></label>
          </div>
<div class="checkbox">
            <label><input data-filter="transport and transmittal" type="checkbox" value="Equipment archived"><span class="cb-text">Equipment archived</span></label>
          </div>
			<div class="checkbox">
            <label><input data-filter="transport and transmittal" type="checkbox" value="High security carrier service guide"><span class="cb-text">High security carrier service guide</span></label>
          </div>
		 </fieldset>
      </details>	
		<details class="wp-filter-group">
        <summary class="wp-filter-group-toggle"><i aria-hidden="true" class="fa-solid fa-chevron-down wp-filter-chevron"></i><span class="wp-filter-summary-label">Approved date</span>
        </summary>
			<fieldset>
			 <legend class="wb-inv">Approved date</legend>
			 <div><p class="small">For example, 2005, 21/11/2014, May 27, 2024</p></div>
             <label class="re-select-label" for="dt_mindate">Before</label><input data-column="0" class="re-input-text" id="dt_mindate" name="dt_mindate" type="text"> 
			 <label class="re-select-label mrgn-tp-md" for="dt_maxdate">After</label><input data-column="0" class="re-input-text" id="dt_maxdate" name="dt_maxdate" type="text">
			</fieldset>
		</details>
	</div>
	</aside>
	</div>
  <div class="col-md-9" id="wp-results-col">
	  <h2 class="wb-inv">List of security equipment items</h2>
     <div aria-label="Active filters" aria-live="polite" id="news-active-filters" role="status"></div> 
     <div id="wp-toolbar">
     <p id="news-count" aria-live="polite"><strong id="news-count-num">0</strong>&nbsp;security equipment items found</p>
      <div id="wp-sort">
        <label for="news-sort-select">Sort by:</label>
        <select aria-label="Sort profiles" id="news-sort-select">
          <option value="newest">Updated (newest)</option>
          <option value="oldest">Updated (oldest)</option>
        </select>
	  </div>
	</div>
    <div aria-label="News" id="news-grid" role="list"></div>
    <p id="news-no-results">No news or communications match your current filters.</p>
   <nav aria-label="Pagination" class="rcmp-item-pagination" id="rcmp-content-page">
      <div class="rcmp-item-pagination__prev" id="news-prev-wrap">
        <button aria-label="Previous page" class="rcmp-item-pagination__link" id="news-prev" type="button">
          <i aria-hidden="true" class="rcmp-item-pagination__icon fa-solid fa-chevron-left"></i>
          <span class="rcmp-item-pagination__link-title">Previous<span class="rcmp-visually-hidden"> page</span></span>
        </button>
      </div>
      <ul class="rcmp-item-pagination__list" id="news-page-list"></ul>
      <div class="rcmp-item-pagination__next" id="news-next-wrap">
        <button aria-label="Next page" class="rcmp-item-pagination__link" id="news-next" type="button">
          <span class="rcmp-item-pagination__link-title">Next<span class="rcmp-visually-hidden"> page</span></span>
          <i aria-hidden="true" class="rcmp-item-pagination__icon fa-solid fa-chevron-right"></i>
        </button>
      </div>
    </nav>
	  </div>
</div>  
<script>
	(function () {
  'use strict';
	Object.keys(openCats).forEach(function(cat) {
      var cb = document.querySelector('input[data-filter="' + cat + '"]');
      if (cb) {
        var details = cb.closest('details.wp-filter-group');
        if (details) details.open = true;}
    });
  }
  applyQueryString();
  refresh();
}());
</script>
<script>
(function () {
  'use strict';
  var lang = document.documentElement.lang === 'fr' ? 'fr' : 'en';
  var I18N = {
    en: {
categoryLabels:  {assault: 'Assault', be: 'Break and enter', disturbance: 'Disturbance', emergency: 'Emergency', homicide: 'Homicide', national: 'National security', drugs: 'Illicit drugs', missing: 'Missing person', crime: 'Organized crime', property: 'Property damage', public: 'Public interest', theft: 'Theft', traffic: 'Traffic', trafficking: 'Trafficking', wanted: 'Wanted', weapons: 'Weapons' },
 territoryLabels:  { alberta: 'Alberta', bc: 'British Columbia', manitoba: 'Manitoba', nb: 'New Brunswick', nl: 'Newfoundland and Labrador', nwt: 'Northwest Territories', ns: 'Nova Scotia', nunavut: 'Nunavut', ontario: 'Ontario', pei: 'Prince Edward Island', saskatchewan: 'Saskatchewan RCMP', yukon: 'Yukon RCMP' },
regionLabels:  { alberta: 'Alberta RCMP', bc: 'British Columbia RCMP', central: 'Federal Policing Central Region', eastern: 'Federal Policing Eastern Region', nw: 'Federal Policing Northwest Region', pacific: 'Federal Policing Pacific Region', manitoba: 'Manitoba RCMP', nb: 'New Brunswick RCMP', nl: 'Newfoundland and Labrador RCMP', nwt: 'Northwest Territories RCMP', ns: 'Nova Scotia RCMP', nunavut: 'Nunavut  RCMP', pei: 'Prince Edward Island RCMP', depot: 'RCMP Depot Division', hq: 'RCMP National Headquarters', quebec: 'Quebec', saskatchewan: 'Saskatchewan', yukon: 'Yukon' },		
      removeFilter:   'Remove filter: ',
      profileHref:    'news-nouvelles-en.html',
      viewProfile:    'View profile: ',
	  badge:          'Badge: ',	
      category:       'Category\u00A0: ',
	  territory:      'Territory\u00A0: ',	
      region:         'Region\u00A0: ',
      summary:        'Summary\u00A0: ',
	  tag:            'Tag: ',
      ofPages:        ' of ',
      showing:        'Showing\u00A0: ',
      orSep:          'or'
    },
    fr: {
categoryLabels:  {assault: 'Assault', be: 'Break and enter', disturbance: 'Disturbance', emergency: 'Emergency', homicide: 'Homicide', national: 'National security', drugs: 'Illicit drugs', missing: 'Missing person', crime: 'Organized crime', property: 'Property damage', public: 'Public interest', theft: 'Theft', traffic: 'Traffic', trafficking: 'Trafficking', wanted: 'Wanted', weapons: 'Weapons' },
territoryLabels:  { alberta: 'Alberta', bc: 'British Columbia', manitoba: 'Manitoba', nb: 'New Brunswick', nl: 'Newfoundland and Labrador', nwt: 'Northwest Territories', ns: 'Nova Scotia', nunavut: 'Nunavut', ontario: 'Ontario', pei: 'Prince Edward Island', quebec: 'Quebec', saskatchewan: 'Saskatchewan', yukon: 'Yukon' },		
regionLabels:  { alberta: 'Alberta RCMP', bc: 'British Columbia RCMP', central: 'Federal Policing Central Region', eastern: 'Federal Policing Eastern Region', nw: 'Federal Policing Northwest Region', pacific: 'Federal Policing Pacific Region', manitoba: 'Manitoba RCMP', nb: 'New Brunswick RCMP', nl: 'Newfoundland and Labrador RCMP', nwt: 'Northwest Territories RCMP', ns: 'Nova Scotia RCMP', nunavut: 'Nunavut  RCMP', pei: 'Prince Edward Island RCMP', depot: 'RCMP Depot Division', hq: 'RCMP National Headquarters', quebec: 'Quebec', saskatchewan: 'Saskatchewan', yukon: 'Yukon' },		
      removeFilter:   'Retirer le filtre\u00A0: ',
      profileHref:    'news-nouvelles-fr.html',
      viewProfile:    'Voir le profil\u00A0: ',
	  badge:          'Badge: ',	
	  category:       'Category\u00A0: ',
	  territory:      'Territory\u00A0: ',	
      region:         'Region\u00A0: ',
	  updated:        'Mise à jour\u00A0: ',
      summary:        'Sommaire\u00A0: ',
	  tag:            'Tag: ',	
      ofPages:        ' sur ',
      showing:        'Affichage\u00A0:',
      orSep:          'ou'
    }
  };
  var t  = I18N[lang];
  var $  = document.getElementById.bind(document);
  var ni = lang === 'fr' ? 1 : 0;
  // [nameEN, nameFR, file, category, location, territory, region, summary, updated, views]
  var RAW = [
    ['RCMP and CBSA dismantle crime group after nearly 250&nbsp;kg of cocaine is detected in shipping container in Halifax', 'RCMP and CBSA dismantle crime group after nearly 250&nbsp;kg of cocaine is detected in shipping container in Halifax', ' ', 'Organized crime', 'Halifax', 'Nova Scotia', 'Nova Scotia RCMP', 'RCMP and CBSA dismantle crime group', '2026-05-08&nbsp;13:10:03', ' ' ],
    ['Bay St. George RCMP issue warning about counterfeit currency circulating in the area', 'Bay St. George RCMP issue warning about counterfeit currency circulating in the area', ' ', 'Organized crime', 'Bay St. George', 'Nunavut', 'Nunavut RCMP', 'Counterfeit currency circulating in the Bay St. George area', '2026-05-07&nbsp;12:05:11', ' ' ],
    ['Suspects arrested after replica handgun seen inside Morris hospital', 'Suspects arrested after replica handgun seen inside Morris hospital', ' ', 'Weapons', 'Morris', 'Manitoba', 'Manitoba RCMP', 'Suspects arrested in Morris', '2026-05-06&nbsp;14:45:37', '<div class="news-card-format-tag">Emergency</div>' ],
    ['RCMP seeking public’s help following counterfeit money circulation', 'RCMP seeking public’s help following counterfeit money circulation', ' ', 'Organized crime',  'Charlottetown', 'Prince Edward Island', 'Prince Edward Island RCMP', 'Seeking public’s help following counterfeit money circulation', '2026-05-05&nbsp;09:15:33', ' ' ],
    ['Comox Valley RCMP looking to locate suspect vehicle after hit-and-run', 'Comox Valley RCMP looking to locate suspect vehicle after hit-and-run', '<span class="label label-default">Updated</span>', 'Wanted persons', 'Comox Valley', 'British Columbia', 'British Columbia RCMP', 'Looking to locate suspect vehicle after hit-and-run', '2026-05-04&nbsp;12:10:55', '<div class="news-card-format-tag">Wanted</div>' ],
    ['Joint Forces Operations results in Multiple Drug Related Arrests', 'Joint Forces Operations Results in Multiple Drug Related Arrests', ' ', 'Illicit drugs',  'Quebec City', 'Quebec',  'Federal Policing Central Region', 'Multiple drug-related arrests', '2026-05-03&nbsp;08:13:03', ' ' ],
    ['Missing 49-year-old woman', 'Missing 49-year-old woman', '<span class="label label-danger">Located</span>', 'Missing persons', 'Steinbach', 'Manitoba', 'Federal Policing Western Region', 'Missing 49-year-old woman, last seen April 30, 2026', '2026-05-02&nbsp;10:09:45', '<div class="news-card-format-tag">Missing</div>' ],
    ['Regina RCMP served an IRP on Monday morning', 'Regina RCMP served an IRP on Monday morning', ' ', 'Disturbance', 'Regina', 'Saskatchewan', 'Saskatchewan RCMP', 'Regina RCMP served an IRP', '2026-04-30&nbsp;15:11:41', ' ' ],
    ['Antigonish County District RCMP charges man after he flees from officers', 'Antigonish County District RCMP charges man after he flees from officers', ' ', 'Break and enter', 'Antigonish', 'Nova Scotia', 'Nova Scotia RCMP', 'RCMP charges man after he flees from officers', '2026-04-28&nbsp;11:11:33', ' '],
    ['RCMP opening ceremonies for new detachment in the City of Pitt Meadows', 'RCMP opening ceremonies for new detachment in the City of Pitt Meadows', ' ', 'Public interest', 'Pitt Meadows', 'British Columbia', 'British Columbia RCMP', 'New detachment in the city of Pitt Meadows', '2026-04-26&nbsp;14:11:11', ' ' ],
	['Police Dog Service, conducted a targeted vehicle stop in Summerside', 'Police Dog Service, conducted a targeted vehicle stop in Summerside', ' ', 'Traffic', 'Summerside', 'British Columbia', 'British Columbia RCMP', 'Targeted vehicle stop in Summerside', '2026-04-26&nbsp;12:12:03', ' ' ],  
    ['Alberta RCMP enforces safe driving during Canada Road Safety Week and Victoria Day long weekend', 'Alberta RCMP enforces safe driving during Canada Road Safety Week and Victoria Day long weekend', ' ', 'Traffic', 'Edmonton', 'Alberta', 'Alberta RCMP', 'Safe driving during Canada Road Safety Week and Victoria Day long weekend', '2026-04-24&nbsp;07:11:03', ' ' ],
    ['RCMP seek public assistance to identify suspect in bus driver assault', 'RCMP seek public assistance to identify suspect in bus driver assault', ' ', 'Wanted persons', 'Ottawa', 'Ontario','RCMP National Headquarters', 'Seeking public assistance to identify suspect in bus driver assault', '2026-04-22&nbsp;16:33:13', ' ' ]
  ];
  var PROFILES = RAW.map(function (r, i) {
    return {
      id:        i + 1,
      name:      r[ni],
	  badge:     r[2], 	
      category:  r[3],
	  location:  r[4],	
      territory: r[5],
      region:    r[6],
      summary:   r[7],
      updated:   r[8],
	  tag:       r[9]
    };
  });
  var PER_PAGE    = 9;
  var currentPage = 1;
  var activeData  = PROFILES.slice();
  var grid         = $('news-grid');
  var countNum     = $('news-count-num');
  var noResults    = $('news-no-results');
  var sortSel      = $('news-sort-select');
  var prevBtn      = $('news-prev');
  var nextBtn      = $('news-next');
  var activeTagsEl = $('news-active-filters');
  var pagination   = $('rcmp-content-page');
  var checkboxes   = document.querySelectorAll('#news-filters input[type="checkbox"]');
  function updateBadges() {
    checkboxes.forEach(function (cb) {
      var cat = cb.dataset.filter;
      var val = cb.value;
      var count = PROFILES.filter(function (p) {
        return p[cat] === val;
      }).length;
	 var badge = cb.closest('label').querySelector('.wp-filter-badge');
      if (badge) badge.textContent = count;
    });	
  }
  function sortData(data, mode) {
    return data.slice().sort(function (a, b) {
      if (mode === 'newest') return b.updated.localeCompare(a.updated);
      if (mode === 'oldest') return a.updated.localeCompare(b.updated);
      return 0;
    });
  }
  function getActiveFilters() {
    var active = { category: [], territory: [], region: [] };
    checkboxes.forEach(function (cb) {
      if (cb.checked) active[cb.dataset.filter].push(cb.value);
    });
    return active;
  }
  function filterData(filters) {
    return PROFILES.filter(function (p) {
    return !filters.category.length || filters.category.indexOf(p.category) > -1;
	return !filters.location.length || filters.location.indexOf(p.location) > -1;	
	return !filters.territory.length || filters.territory.indexOf(p.territory) > -1;
	return !filters.region.length || filters.region.indexOf(p.region) > -1;	
    });
  }
  function renderTags(filters) {
    activeTagsEl.innerHTML = '';
    var allTags = [];
    Object.keys(filters).forEach(function (cat) {
      filters[cat].forEach(function (val) {
        allTags.push({ cat: cat, val: val });
      });
    });
    if (!allTags.length) return;
    var showingLabel = document.createElement('span');
    showingLabel.className = 'wp-filter-showing-label';
    showingLabel.textContent = t.showing;
    activeTagsEl.appendChild(showingLabel);
    allTags.forEach(function (item, index) {
      var label = item.cat === 'category' ? (t.categoryLabels[item.val] || item.val) : item.val.replace(/-/g, ' ');
	  var label = item.cat === 'location' ? (t.locationLabels[item.val] || item.val) : item.val.replace(/-/g, ' ');
	  var label = item.cat === 'territory' ? (t.territoryLabels[item.val] || item.val) : item.val.replace(/-/g, ' ');
	  var label = item.cat === 'region' ? (t.regionLabels[item.val] || item.val) : item.val.replace(/-/g, ' ');
      if (index > 0) {
        var sep = document.createElement('span');
        sep.className = 'wp-filter-tag-sep';
        sep.textContent = t.orSep;
        activeTagsEl.appendChild(sep);
      }
      var tag = document.createElement('span');
      tag.className = 'wp-filter-tag';
      tag.innerHTML =
        label + ' <button type="button" aria-label="' + t.removeFilter + label + '">\u2715</button>';
      tag.querySelector('button').addEventListener('click', function () {
        var cb = document.querySelector('input[data-filter="' + item.cat + '"][value="' + item.val + '"]');
        if (cb) { cb.checked = false; refresh(); }
      });
      activeTagsEl.appendChild(tag);
    });
  }
  function renderGrid(data, page) {
    var slice = data.slice((page - 1) * PER_PAGE, page * PER_PAGE);
    grid.innerHTML = '';
    var show = !!slice.length;
    noResults.style.display  = show ? 'none'  : 'block';
    pagination.style.display = show ? 'block' : 'none';
    if (!show) return;
    slice.forEach(function (p) {
      var li = document.createElement('div');
      li.setAttribute('role', 'listitem');
      li.innerHTML =
		  '<div class="news-card">' + '<div class="news-card-body">' + p.tag +
		  '<dl>' +
          '<dt>' + '<a href="' + t.profileHref + '" aria-label="' + t.viewProfile + p.name + '">' + '<div class="wb-inv">' + p.name + '</div>' + '<strong>' + p.name  + '</strong>' + '</a>' + '&nbsp;' + p.badge + '</dt>' +
		  '<dd>' + '<div class="wb-inv">' + t.updated + '</div>' + '<ol class="list-inline"><li>' + p.updated + '&nbsp;&nbsp;' + '|' + '</li>' +  
		  '<li>' + '<div class="wb-inv">' + t.region + '</div>' + p.region  + '&nbsp;&nbsp;|' +  '</li>' +
		  '<li>' + '<div class="wb-inv">' + t.category + '</div>' + p.category + '</li></ol></dd>' +
		  '<dd>' + '<div class="wb-inv">' + t.location + '</div>' + '<strong>' + p.location  + ',' + '&nbsp;<div class="wb-inv">' + t.territory + '</div>' + p.territory + '</strong></dd>' +
          '<dd>' + '<div class="wb-inv">' + t.summary + '</div>' + p.summary + '</dd>' +
		  '</dl>' + '</div>' + '</div>';
      grid.appendChild(li);
    });
  }
  function renderPagination(total, page) {
    var pages    = Math.ceil(total / PER_PAGE);
    var pageList = $('news-page-list');
    prevBtn.disabled                    = page <= 1;
    nextBtn.disabled                    = page >= pages;
    prevBtn.parentElement.style.visibility = page <= 1     ? 'hidden' : '';
    nextBtn.parentElement.style.visibility = page >= pages ? 'hidden' : '';
    if (!pageList) return;
    pageList.innerHTML = '';
    var slots = buildPageSlots(page, pages);
    slots.forEach(function (slot) {
      var li = document.createElement('li');
      if (slot === '…') {
        li.className = 'rcmp-item-pagination__item rcmp-item-pagination__item--ellipsis';
        li.setAttribute('aria-hidden', 'true');
        li.textContent = '⋯';
      } else {
        li.className = 'rcmp-item-pagination__item' + (slot === page ? ' rcmp-item-pagination__item--current' : '');
        var btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'rcmp-item-pagination__item-link';
        btn.setAttribute('aria-label', t.pageLabel + slot);
        if (slot === page) btn.setAttribute('aria-current', 'page');
        btn.textContent = slot;
        btn.addEventListener('click', function () {
          currentPage = slot;
          draw();
          grid.scrollIntoView({ behavior: 'smooth', block: 'start' });
        });
        li.appendChild(btn);
      }
      pageList.appendChild(li);
    });
  }
  function buildPageSlots(page, pages) {
    if (pages <= 7) {
      var all = [];
      for (var i = 1; i <= pages; i++) all.push(i);
      return all;
    }
    var slots = [1];
    if (page > 3) slots.push('…');
    for (var p = Math.max(2, page - 1); p <= Math.min(pages - 1, page + 1); p++) slots.push(p);
    if (page < pages - 2) slots.push('…');
    slots.push(pages);
    return slots;
  }
  function draw() {
    renderGrid(activeData, currentPage);
    renderPagination(activeData.length, currentPage);
  }
  function refresh() {
    var filters  = getActiveFilters();
    activeData  = sortData(filterData(filters), sortSel.value);
    currentPage = 1;
    countNum.textContent = activeData.length;
    renderTags(filters);
    draw();
  }
  checkboxes.forEach(function (cb) { cb.addEventListener('change', refresh); });
  sortSel.addEventListener('change', function () {
    activeData  = sortData(activeData, sortSel.value);
    currentPage = 1;
    draw();
  });
  function paginate(dir, btn) {
    currentPage += dir;
    draw();
    grid.scrollIntoView({ behavior: 'smooth', block: 'start' });
    btn.blur();
  }
  prevBtn.addEventListener('click', function () {
    if (currentPage > 1) paginate(-1, prevBtn);
  });
  nextBtn.addEventListener('click', function () {
    if (currentPage < Math.ceil(activeData.length / PER_PAGE)) paginate(1, nextBtn);
  });
  updateBadges();
  refresh();
}());
</script>
