---
layout: default
theme: missing
title: Canada's Missing - Profile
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
    --rcmp-charcoil: #363636;
    --rcmp-white: #fff;
    --rcmp-focus: #fd0;

        --gcds-card-box-shadow: 0 0.125rem 0.5rem 0.125rem #00000010;
 }

 .lead {
    color: var(--c-black);
    text-transform: uppercase;
    font-family: var(--font-display);
    font-size: 2rem;
    font-weight: 300;
}

/* Missing person card */

.rcmp-missing-card {
    position: relative;
    display: block;
    height: 100%;
    max-width: 34.125rem;
    box-sizing: border-box;
    background-color: #ffffff;
    border: 2px solid var(--rcmp-red-dark);
    border-radius: 25px;
    padding: 2.25rem 1.5rem;
    overflow: hidden;

}

/* Category label */

.rcmp-missing-card-label {
    position: absolute;
    top: 0;
    left: 0;
    display: inline-block;
    background-color: var(--rcmp-red-dark);
    color: var(--rcmp-white);
    font-size: 0.85em;
    font-weight: 700;
    line-height: 28px;
    padding: 0 32px;
    border-radius: 0;
    z-index: 1;
}

/* Image container */

.rcmp-missing-card-image {
    display: flex;
    flex-direction: column;
    aspect-ratio: 16 / 9;
    justify-content: center;
    align-items: center;
    background-color: var(--rcmp-grey-lt);
    margin: 0 0px;
    padding: 0;
    min-height: 205px;
    overflow: hidden;
}

/* Image */

.rcmp-missing-card-image img {
    display: block;
    max-width: 100%;
    max-height: 300px;
    width: auto;
    height: auto;
    object-fit: contain;
}

/* Description */

.rcmp-missing-card-content {
    padding: 15px;
}

.rcmp-missing-card-content p {
    margin: 0;
    line-height: 1.5;
}
/* Physical description */

.rcmp-missing-details {
    width: 100%;
    padding: 10px 0;
}

.rcmp-missing-details dl {
    margin: 0;
}

.rcmp-missing-details-row {
    display: grid;
    grid-template-columns: 36% 64%;
    padding: 9px 0;
    align-items: start;
}

.rcmp-missing-details dt {
    font-weight: 700;
    margin: 0;
}

.rcmp-missing-details dd {
    margin: 0;
    overflow-wrap: anywhere;
}

/* Responsive layout */

@media (max-width: 767px) {
    .rcmp-missing-details {
        margin-top: 25px;
    }
}

/* Clothing and features / Image gallery */

.rcmp-profile-sections {
    margin-top: 30px;
    margin-bottom: 40px;
}

.rcmp-profile-section {
    width: 100%;
}

.rcmp-profile-section h2 {
    font-size: 1.5rem;
    font-weight: 700;
    line-height: 1.3;
    margin: 0 0 15px;
    padding-bottom: 8px;
    border-bottom: 2px solid var(--rcmp-red-dark);
}

/* Clothing and features */

.rcmp-clothing-details {
    margin: 0;
}

.rcmp-clothing-row {
    display: grid;
    grid-template-columns: 36% 64%;
    padding: 7px 0;
    align-items: start;
}

.rcmp-clothing-row dt {
    font-weight: 700;
    margin: 0;
}

.rcmp-clothing-row dd {
    margin: 0;
    overflow-wrap: anywhere;
}

/* Image gallery */

.rcmp-image-gallery {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
    max-width: 360px;
    padding: 10px 15px;
}

.rcmp-gallery-item {
    display: block;
    width: 100%;
    aspect-ratio: 1 / 1;
    overflow: hidden;
    background-color: var(--rcmp-grey-lt);
    border: 0;
    padding: 0;
    cursor: pointer;
}

.rcmp-gallery-item img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.rcmp-gallery-item:hover {
    outline: 2px solid var(--rcmp-red-dark);
    outline-offset: 2px;
}

.rcmp-gallery-item:focus-visible {
    outline: 3px solid var(--rcmp-focus);
    outline-offset: 3px;
}

/* Mobile */

@media (max-width: 767px) {
    .rcmp-profile-sections {
        margin-top: 25px;
    }

    .rcmp-profile-section {
        margin-bottom: 30px;
    }

    .rcmp-image-gallery {
        padding: 10px 0;
    }
}



 </style>
<!-- <h1>Bonnie Shirley AINSLIE LAFRAMBOISE</h1> -->
<p class="lead mrgn-tp-0 mrgn-bttm-lg">Case reference: 2020008707
<br>Missing from: Toronto, ON</p>

<div class="row">

  <div class="col-md-6 col-sm-12">

    <div class="rcmp-missing-card">
      <span class="rcmp-missing-card-label">
        Missing person
      </span>

      <div class="rcmp-missing-card-image">
        <img src="https://dummyimage.com/478x278/000/fff.jpg" alt="Bonnie Anise Laframboise" class="img-responsive">
      </div>

      <div class="rcmp-missing-card-content">
        <p>
          On the evening of June 23, 1978, Bonnie Anise
          Laframboise was seen for the last time as she
          went for a walk in Toronto, Ontario. Shortly
          after midnight, Bonnie called her husband to
          tell him she was lost.
        </p>
      </div>
    </div>
  </div>

  <div class="col-md-6 col-sm-12">

    <section class="rcmp-missing-details" aria-label="Physical description">
      <dl>

        <div class="rcmp-missing-details-row">
          <dt>Alias</dt>
          <dd>Shirley Laframboise</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Missing since</dt>
          <dd>June 23, 1978</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Year of birth</dt>
          <dd>1951</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Age at disappearance</dt>
          <dd>26</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Gender</dt>
          <dd>Female</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Bio group</dt>
          <dd>Indigenous (First Nations, Inuit, Métis)</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Eyes</dt>
          <dd>Blue</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Hair</dt>
          <dd>Red, long</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Teeth</dt>
          <dd>Good</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Height</dt>
          <dd>155 cm (5 ft 1 in)</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Weight</dt>
          <dd>64 kg (141.1 lbs)</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Build</dt>
          <dd>Heavy</dd>
        </div>

        <div class="rcmp-missing-details-row">
          <dt>Complexion</dt>
          <dd>Light/Fair</dd>
        </div>
      </dl>
    </section>
  </div>
</div>

<!-- Clothing and features / Image gallery -->

<div class="row rcmp-profile-sections">

    <!-- Clothing and features -->

    <div class="col-md-6 col-sm-12">

        <section class="rcmp-profile-section"
                 aria-labelledby="clothing-title">

            <h2 id="clothing-title">Clothing and features</h2>

            <dl class="rcmp-clothing-details">

                <div class="rcmp-clothing-row">
                    <dt>Belt</dt>
                    <dd>Dark blue, Gold buckle</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Blouse</dt>
                    <dd>Light blue, Dark blue flowers</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Pants</dt>
                    <dd>Black, Denim</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Hat</dt>
                    <dd>Orange, Dark blue flowers</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Socks</dt>
                    <dd>Orange, Blue stripes</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Shoes</dt>
                    <dd>Dark blue, Light blue stripes</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Vest</dt>
                    <dd>Dark blue, Orange flowers</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Glasses</dt>
                    <dd>Gold</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Purse</dt>
                    <dd>Purple, Leather, GUESS</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Other</dt>
                    <dd>Blackberry cell phone, model 8230 flip phone</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Amputation</dt>
                    <dd>Right middle finger</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Broken bones</dt>
                    <dd>Right little finger</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Deformity</dt>
                    <dd>Right index finger. Previously broken and healed in a deformed position</dd>
                </div>

                <div class="rcmp-clothing-row">
                    <dt>Tattoo</dt>
                    <dd>Right Shoulder, BONNY + BRIAN</dd>
                </div>

            </dl>

        </section>

    </div>


    <!-- Image gallery -->

    <div class="col-md-6 col-sm-12">

        <section class="rcmp-profile-section"
                 aria-labelledby="gallery-title">

            <h2 id="gallery-title">Image gallery</h2>

            <div class="rcmp-image-gallery">

                <a class="rcmp-gallery-item"
                   href="image-1.jpg"
                   aria-label="View image 1">

                    <img src="image-1.jpg"
                         alt="Portrait photograph">

                </a>

                <a class="rcmp-gallery-item"
                   href="image-2.jpg"
                   aria-label="View image 2">

                    <img src="image-2.jpg"
                         alt="Additional portrait photograph">

                </a>

                <a class="rcmp-gallery-item"
                   href="image-3.jpg"
                   aria-label="View image 3">

                    <img src="image-3.jpg"
                         alt="Mobile phone">

                </a>

                <a class="rcmp-gallery-item"
                   href="image-4.jpg"
                   aria-label="View image 4">

                    <img src="image-4.jpg"
                         alt="Purple purse">

                </a>

            </div>

        </section>

    </div>

</div>
 <!-- <div class="gcds-card">
    <span id="gcds-badge" class="gcds-badge"><strong>Missing person</strong></span><img src="https://dummyimage.com/365x205/000000/FFFFFF.png" alt="{imgAlt ? imgAlt : ''}" class="gcds-card__image"><gcds-link href="{href}"><slot name="title">{cardTitle}</slot></gcds-link>On the evening of June 23, 1978, Bonnie Ainslie Laframboise was seen for the last time as she went for a walk in Toronto, Ontario. Shortly after midnight, Bonnie called her husband to tell him she was lost.
  </div>-->


 <!-- Asset -->
<!-- <img src="/assets/{file}" alt="{alt}" class="{className}"> -->

<!-- Details -->
<!-- <dl aria-label="{label}" class="w-full max-w-[554px] text-[18px] leading-[normal] tracking-[-0.36px]" style="{displayAxes}">
  <div class="grid grid-cols-[minmax(0,36%)_minmax(0,1fr)] gap-x-3 py-[9px] sm:gap-x-5 {term === 'Tattoo' || term === 'Deformity' ? 'lg:min-h-[72px]' : ''}">
    <dt class="font-case-display-bold font-bold">{term}</dt>
    <dd class="font-case-display [overflow-wrap:anywhere]">{value}</dd>
  </div>
</dl> -->

<!-- ProfileCard -->
<!-- <button type="button" aria-pressed="{selected}" class="relative flex w-full max-w-[546px] cursor-pointer flex-col items-start gap-6 overflow-hidden rounded-[25px] border border-[#8c8c8c] bg-white px-6 py-9 text-left hover:bg-[#f2f2f2] focus-visible:outline-[#1354ec] aria-pressed:border-[#1354ec] aria-pressed:ring-3 aria-pressed:ring-[#1354ec] aria-pressed:ring-offset-2"><span class="relative block aspect-[498/279] w-full overflow-hidden bg-[#f2f2f2]"><img src="/assets/057dd0b102ca9035.png" alt="" class="absolute inset-0 size-full object-cover"><img src="/assets/32508275a726a4dc.png" alt="Portrait of Bonnie Ainslie Laframboise" class="absolute inset-0 size-full object-contain"></span><span class="font-case-display text-[18px] leading-[normal] tracking-[-0.36px] text-[#333]" style="{displayAxes}">On the evening of June 23, 1978, Bonnie Ainslie Laframboise was seen for the last time as she went for a walk in Toronto, Ontario. Shortly after midnight, Bonnie called her husband to tell him she was lost.</span><span class="absolute -top-px -left-px bg-case-red px-8 font-case-bold text-[18px] font-bold leading-7 text-white" style="{textAxes}">Missing person</span></button> -->

<!-- ImageGallery -->
<section aria-labelledby="gallery-title">
  <h2 id="gallery-title" class="{sectionHeading}" style="{textAxes}">Image gallery</h2>
  <div class="p-6">
    <div class="grid max-w-[360px] grid-cols-2 gap-[10px]">
      <button type="button" aria-label="Enlarge: {alt}" aria-haspopup="dialog" class="aspect-square min-h-11 min-w-11 cursor-zoom-in overflow-hidden bg-[#f2f2f2] hover:ring-2 hover:ring-case-red"><img src="/assets/{file}" alt="{alt}" class="size-full object-cover"></button>
    </div>
  </div>
  <dialog aria-labelledby="lightbox-title" class="m-auto max-h-[calc(100dvh-2rem)] w-[min(42rem,calc(100%-2rem))] max-w-none overflow-auto rounded-xl bg-white p-4 text-[#151515] shadow-xl backdrop:bg-black/70 print:hidden">
    <div class="flex flex-wrap items-center justify-between gap-2">
      <h2 id="lightbox-title" class="font-case-bold text-xl font-bold" style="{textAxes}">Image gallery</h2>
      <button type="button" autofocus class="min-h-11 cursor-pointer rounded px-3 hover:bg-[#f2f2f2]">Close</button>
    </div>
    <figure aria-live="polite">
      <div class="grid h-[min(56dvh,32rem)] place-items-center bg-[#f2f2f2]">
        <img src="/assets/{image.file}" alt="{image.alt}" class="max-h-full max-w-full object-contain">
      </div>
      <figcaption class="py-3 text-center text-sm">{image.alt} · {current + 1} of {gallery.length}</figcaption>
    </figure>
    <div class="flex flex-wrap justify-between gap-2">
      <button type="button" class="min-h-11 cursor-pointer rounded bg-case-red px-4 text-white hover:bg-[#1f497a]">Previous</button><button type="button" class="min-h-11 cursor-pointer rounded bg-case-red px-4 text-white hover:bg-[#1f497a]">Next</button>
    </div>
  </dialog>
</section>

<!-- Reporting -->
<section aria-labelledby="tip-title" class="pt-10 lg:pt-14">
  <h2 id="tip-title" class="{sectionHeading}" style="{textAxes}">Submit a tip</h2>
  <div class="mt-10 max-w-[759px] border-l-4 border-[#ecb731] px-5 py-4 text-[#25231f]">
    <h3 class="font-case-bold text-[21.9px] font-bold leading-[30px] tracking-[-0.438px] text-[#333]" style="{textAxes}">Status</h3>
    <p class="font-case-display text-[18px] leading-[normal] tracking-[-0.36px]" style="{displayAxes}">
      As of November 12, 2026. Verify current information and status at <a class="hover:underline" href="https://www.canadasmissing.ca">www.canadasmissing.ca</a> or contact the agency below.
    </p>
  </div>
  <div class="mt-12 max-w-[759px] border-l-4 border-[#269abc] px-5 pt-4 text-[#333] lg:mt-20">
    <h3 class="font-case-bold text-[21.9px] font-bold leading-[30px] tracking-[-0.438px]" style="{textAxes}">If you have information on this case, please contact any of the following</h3>
    <ol class="list-decimal pl-[30px] font-case-regular text-[20px] leading-8 tracking-[-0.36px] [overflow-wrap:anywhere]" style="{textAxes}">
      <li>
        Toronto Police Service <a href="tel:+14168085110" class="hover:underline">416-808-5110</a>;<a href="mailto:missingpersons@torontopolice.on.ca" class="hover:underline">missingpersons@torontopolice.on.ca</a>
        <br>
        Reference Case#: 1978-6245.D55
      </li>
      <li>
        Crime Stoppers: <a href="tel:+18002228477" class="hover:underline">1-800-222-TIPS(8477)</a> or online at <a class="underline underline-offset-2 hover:text-case-red" href="https://www.canadiancrimestoppers.org/submit-a-tip/submit-a-tip" target="_blank" rel="noreferrer">https://www.canadiancrimestoppers.org/submit-a-tip/submit-a-tip</a>
        <br>
        Crime Stoppers provides anonymous tipping
      </li>
      <li>
        Send email to the National Centre for Missing Persons and Unidentified Remains at:
        <br>
        <a class="underline underline-offset-2 hover:text-case-red" href="mailto:canadasmissing-disparuscanada@rcmp-grc.gc.ca">canadasmissing-disparuscanada@rcmp-grc.gc.ca</a>
      </li>
    </ol>
  </div>
</section>

<!-- Poster
<article class="hidden print:block print:text-black">
  <h1 class="font-case-bold text-4xl font-bold" style="{textAxes}">Missing person</h1>
  <h2 class="mt-2 font-case-bold text-2xl font-bold" style="{textAxes}">Bonnie Shirley AINSLIE LAFRAMBOISE</h2>
  <p>Case reference: 2020008707 · Missing from: Toronto, ON</p>
  <div class="mt-5 flex items-start gap-6">
    <img src="/assets/{gallery[1].file}" alt="{gallery[1].alt}" class="w-[32%] object-contain">
    <div>
      <p>On the evening of June 23, 1978, Bonnie Ainslie Laframboise was seen for the last time as she went for a walk in Toronto, Ontario. Shortly after midnight, Bonnie called her husband to tell him she was lost.</p>
      <p class="mt-4">Age at disappearance: 26 · Eyes: Blue · Hair: Red, long · Height: 155 cm (5 ft 1 in)</p>
    </div>
  </div>
  <div class="mt-8 border-t-2 pt-4">
    <h3 class="font-bold">If you have information on this case</h3>
    <p>Toronto Police Service: 416-808-5110 · Reference Case#: 1978-6245.D55</p>
    <p>Crime Stoppers: 1-800-222-TIPS(8477)</p>
    <p>Verify current case information at www.canadasmissing.ca.</p>
  </div>
</article>-->

<!-- App -->
<!--
<div class="min-h-screen border border-black bg-white text-[#151515] lg:min-h-[3176px] print:hidden">
  <main class="-mx-px -mt-px border-t-[10px] border-case-red">
    <div class="mx-auto w-[calc(100%-2rem)] max-w-[1170px] pt-8 pb-16 sm:w-[calc(100%-4rem)] lg:pt-[76px] lg:pb-[120px]">
      <header class="border-b border-[#d6d6d6] pb-7">
        <h1 class="font-case-bold text-[clamp(32px,4vw,50px)] leading-tight font-bold tracking-[-1px] text-black lg:flex lg:min-h-32 lg:items-center lg:leading-[1.15]" style="{textAxes}">Bonnie Shirley AINSLIE LAFRAMBOISE</h1>
        <div class="mt-5 flex flex-wrap items-end justify-between gap-4 lg:mt-0">
          <div class="font-case-bold font-bold tracking-[-0.58px] text-[29px] leading-[29px] text-[#555]" style="{textAxes}">
            <p>Case reference: 2020008707</p>
            <p>Missing from: Toronto, ON</p>
          </div>
          <button type="button" class="group mb-1 flex min-h-12 w-[234px] cursor-pointer items-center justify-center gap-2 rounded-t-md bg-case-red px-4 py-2.5 font-case-medium text-[20px] leading-7 font-medium text-white hover:rounded-b-md hover:bg-[#1f497a]" style="{textAxes}">Print a poster<span class="relative block size-7 shrink-0" aria-hidden="true"><img src="/assets/addf6c6be3b522e5.svg" alt="" class="group-hover:hidden"><img src="/assets/8c98c74c25ae082b.svg" alt="" class="hidden group-hover:block"></span></button>
        </div>
      </header>
      <section aria-label="Personal details" class="grid items-start py-[10px] md:grid-cols-2">
        <div class="md:pr-5 lg:pr-[39px]">
          <button type="button" aria-pressed="{selected}" class="relative flex w-full max-w-[546px] cursor-pointer flex-col items-start gap-6 overflow-hidden rounded-[25px] border border-[#8c8c8c] bg-white px-6 py-9 text-left hover:bg-[#f2f2f2] focus-visible:outline-[#1354ec] aria-pressed:border-[#1354ec] aria-pressed:ring-3 aria-pressed:ring-[#1354ec] aria-pressed:ring-offset-2"><span class="relative block aspect-[498/279] w-full overflow-hidden bg-[#f2f2f2]"><img src="/assets/057dd0b102ca9035.png" alt="" class="absolute inset-0 size-full object-cover"><img src="/assets/32508275a726a4dc.png" alt="Portrait of Bonnie Ainslie Laframboise" class="absolute inset-0 size-full object-contain"></span><span class="font-case-display text-[18px] leading-[normal] tracking-[-0.36px] text-[#333]" style="{displayAxes}">On the evening of June 23, 1978, Bonnie Ainslie Laframboise was seen for the last time as she went for a walk in Toronto, Ontario. Shortly after midnight, Bonnie called her husband to tell him she was lost.</span><span class="absolute -top-px -left-px bg-case-red px-8 font-case-bold text-[18px] font-bold leading-7 text-white" style="{textAxes}">Missing person</span></button>
        </div>
        <div class="pt-[18px] pb-[17px]">
          <dl aria-label="Physical description" class="w-full max-w-[554px] text-[18px] leading-[normal] tracking-[-0.36px]" style="{displayAxes}">
            <div class="grid grid-cols-[minmax(0,36%)_minmax(0,1fr)] gap-x-3 py-[9px] sm:gap-x-5 {term === 'Tattoo' || term === 'Deformity' ? 'lg:min-h-[72px]' : ''}">
              <dt class="font-case-display-bold font-bold">{term}</dt>
              <dd class="font-case-display [overflow-wrap:anywhere]">{value}</dd>
            </div>
          </dl>
        </div>
      </section>
      <div class="grid md:grid-cols-2 lg:w-[calc(100%+16px)]">
        <section aria-labelledby="clothing-title">
          <h2 id="clothing-title" class="{sectionHeading}" style="{textAxes}">Clothing and features</h2>
          <div class="pt-[18px] md:pr-5 lg:pr-[39px]">
            <dl aria-label="Clothing and features" class="w-full max-w-[554px] text-[18px] leading-[normal] tracking-[-0.36px]" style="{displayAxes}">
              <div class="grid grid-cols-[minmax(0,36%)_minmax(0,1fr)] gap-x-3 py-[9px] sm:gap-x-5 {term === 'Tattoo' || term === 'Deformity' ? 'lg:min-h-[72px]' : ''}">
                <dt class="font-case-display-bold font-bold">{term}</dt>
                <dd class="font-case-display [overflow-wrap:anywhere]">{value}</dd>
              </div>
            </dl>
          </div>
        </section>
        <section aria-labelledby="gallery-title">
          <h2 id="gallery-title" class="{sectionHeading}" style="{textAxes}">Image gallery</h2>
          <div class="p-6">
            <div class="grid max-w-[360px] grid-cols-2 gap-[10px]">
              <button type="button" aria-label="Enlarge: {alt}" aria-haspopup="dialog" class="aspect-square min-h-11 min-w-11 cursor-zoom-in overflow-hidden bg-[#f2f2f2] hover:ring-2 hover:ring-case-red"><img src="/assets/{file}" alt="{alt}" class="size-full object-cover"></button>
            </div>
          </div>
          <dialog aria-labelledby="lightbox-title" class="m-auto max-h-[calc(100dvh-2rem)] w-[min(42rem,calc(100%-2rem))] max-w-none overflow-auto rounded-xl bg-white p-4 text-[#151515] shadow-xl backdrop:bg-black/70 print:hidden">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 id="lightbox-title" class="font-case-bold text-xl font-bold" style="{textAxes}">Image gallery</h2>
              <button type="button" autofocus class="min-h-11 cursor-pointer rounded px-3 hover:bg-[#f2f2f2]">Close</button>
            </div>
            <figure aria-live="polite">
              <div class="grid h-[min(56dvh,32rem)] place-items-center bg-[#f2f2f2]">
                <img src="/assets/{image.file}" alt="{image.alt}" class="max-h-full max-w-full object-contain">
              </div>
              <figcaption class="py-3 text-center text-sm">{image.alt} · {current + 1} of {gallery.length}</figcaption>
            </figure>
            <div class="flex flex-wrap justify-between gap-2">
              <button type="button" class="min-h-11 cursor-pointer rounded bg-case-red px-4 text-white hover:bg-[#1f497a]">Previous</button><button type="button" class="min-h-11 cursor-pointer rounded bg-case-red px-4 text-white hover:bg-[#1f497a]">Next</button>
            </div>
          </dialog>
        </section>
      </div>
      <section aria-labelledby="tip-title" class="pt-10 lg:pt-14">
        <h2 id="tip-title" class="{sectionHeading}" style="{textAxes}">Submit a tip</h2>
        <div class="mt-10 max-w-[759px] border-l-4 border-[#ecb731] px-5 py-4 text-[#25231f]">
          <h3 class="font-case-bold text-[21.9px] font-bold leading-[30px] tracking-[-0.438px] text-[#333]" style="{textAxes}">Status</h3>
          <p class="font-case-display text-[18px] leading-[normal] tracking-[-0.36px]" style="{displayAxes}">
            As of November 12, 2026. Verify current information and status at <a class="hover:underline" href="https://www.canadasmissing.ca">www.canadasmissing.ca</a> or contact the agency below.
          </p>
        </div>
        <div class="mt-12 max-w-[759px] border-l-4 border-[#269abc] px-5 pt-4 text-[#333] lg:mt-20">
          <h3 class="font-case-bold text-[21.9px] font-bold leading-[30px] tracking-[-0.438px]" style="{textAxes}">If you have information on this case, please contact any of the following</h3>
          <ol class="list-decimal pl-[30px] font-case-regular text-[20px] leading-8 tracking-[-0.36px] [overflow-wrap:anywhere]" style="{textAxes}">
            <li>
              Toronto Police Service <a href="tel:+14168085110" class="hover:underline">416-808-5110</a>;<a href="mailto:missingpersons@torontopolice.on.ca" class="hover:underline">missingpersons@torontopolice.on.ca</a>
              <br>
              Reference Case#: 1978-6245.D55
            </li>
            <li>
              Crime Stoppers: <a href="tel:+18002228477" class="hover:underline">1-800-222-TIPS(8477)</a> or online at <a class="underline underline-offset-2 hover:text-case-red" href="https://www.canadiancrimestoppers.org/submit-a-tip/submit-a-tip" target="_blank" rel="noreferrer">https://www.canadiancrimestoppers.org/submit-a-tip/submit-a-tip</a>
              <br>
              Crime Stoppers provides anonymous tipping
            </li>
            <li>
              Send email to the National Centre for Missing Persons and Unidentified Remains at:
              <br>
              <a class="underline underline-offset-2 hover:text-case-red" href="mailto:canadasmissing-disparuscanada@rcmp-grc.gc.ca">canadasmissing-disparuscanada@rcmp-grc.gc.ca</a>
            </li>
          </ol>
        </div>
      </section>
    </div>
  </main>
  <footer aria-label="Government of Canada" class="-mx-px bg-[#f5f5f5]">
    <img src="/assets/f734c14c52c179c2.png" alt="Canada’s Missing · Royal Canadian Mounted Police · Government of Canada" class="mx-auto block h-auto w-full">
  </footer>
</div>
<article class="hidden print:block print:text-black">
  <h1 class="font-case-bold text-4xl font-bold" style="{textAxes}">Missing person</h1>
  <h2 class="mt-2 font-case-bold text-2xl font-bold" style="{textAxes}">Bonnie Shirley AINSLIE LAFRAMBOISE</h2>
  <p>Case reference: 2020008707 · Missing from: Toronto, ON</p>
  <div class="mt-5 flex items-start gap-6">
    <img src="/assets/{gallery[1].file}" alt="{gallery[1].alt}" class="w-[32%] object-contain">
    <div>
      <p>On the evening of June 23, 1978, Bonnie Ainslie Laframboise was seen for the last time as she went for a walk in Toronto, Ontario. Shortly after midnight, Bonnie called her husband to tell him she was lost.</p>
      <p class="mt-4">Age at disappearance: 26 · Eyes: Blue · Hair: Red, long · Height: 155 cm (5 ft 1 in)</p>
    </div>
  </div>
  <div class="mt-8 border-t-2 pt-4">
    <h3 class="font-bold">If you have information on this case</h3>
    <p>Toronto Police Service: 416-808-5110 · Reference Case#: 1978-6245.D55</p>
    <p>Crime Stoppers: 1-800-222-TIPS(8477)</p>
    <p>Verify current case information at www.canadasmissing.ca.</p>
  </div>
</article> -->