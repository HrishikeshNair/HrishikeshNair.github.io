---
layout: default
title: "Reflections on 2026"
permalink: /blog/reflections-on-2026/
tags: [life]
---

<!-- Back Button (Top Left) -->
<div style="margin: 2em 0 1em 0;">
  <a href="{{ '/blog/' | relative_url }}" style="color: #49bf9d; font-size: 1.1em; font-weight: 500; text-decoration: none;">
    ← Back
  </a>
</div>

<!-- Post Metadata -->
<div class="post-meta">
  <span>{{ page.date | date: "%B %-d, %Y" }}</span> &nbsp;•&nbsp;
  <span class="post-tags">
    {% for tag in page.tags %}
      <span class="pill post-tag" data-tag="{{ tag }}">{{ tag }}</span>
    {% endfor %}
  </span>
</div>

<br />
<h1 style="text-align: center;">Reflections on 2026</h1>

A few thoughts before we close out 2026

<h3>Checking one off the bucket list</h3>

<!-- start -->
A dream of mine since forever had been to watch a movie in 70mm IMAX. Given that there are only ~40 of these worldwide, and 0 in India, this was something I never thought I'd get to do anytime soon. When our lord and savior Nolan announced that he was bringing The Odyssey, to the big screen, shot entirely on IMAX film cameras, I knew this was it. The closest such theater to me was in Prague, so my friends and I began planning a Europe trip around it. That's when a couple of other theaters in the area started retrofitting their screens, reinforcing their projection booths, and adding extra cooling systems. This gave birth to the largest 70mm IMAX in Europe, Kinepolis Brussels in Belgium. However, we'd already applied for visas through Austria for proximity to Prague, and had to pivot our itinerary from eastern/central to western Europe to accommodate this change. This leads me directly on to my next topic, travel.

<div class="blog-image">
  <a href="/images/blog/Post4/IMAX.jpg" class="lightbox" data-gallery="imax" style="display: block; width: 100%; max-width: 500px; border-bottom: 0;"><img src="/images/blog/Post4/IMAX.jpg" alt="The IMAX logo on the screen before the movie starts, with French and Dutch text underneath" style="display: block;" loading="lazy" /></a>
</div>

<h3>A year on the road</h3>

2026 was one of my most traveled years, and Europe was just a small part of it. Momo in Dharamshala (with a failed audience with the Dalai Lama), Goa for the third year in a row, many, many road trips, and weddings all over the country all ended with me being away from home for over a fifth of the year.

I'm not one for IG trends but they inspired me to check my own travel timeline and build a [tool](https://hrishikeshnair.github.io/projects/trip-summary/) to do it.

<div class="blog-image">
  <div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; align-items: start; width: 100%; max-width: 640px;">
    <!-- PLACEHOLDER: more travel photos. This comment is invisible on the site, so it is safe to push as is.
         Save the photos in images/blog/Post4/ and paste one line per photo directly under this comment (above the two pictures below).
         Pictures in this group sit two per row on every screen, and tapping one opens it full size.
         For a photo that should fill a whole row, add grid-column: 1 / -1; to the style of its <a> line.
         <a href="/images/blog/Post4/FILENAME.jpg" class="lightbox" data-gallery="travel" style="display: block; border-bottom: 0;"><img src="/images/blog/Post4/FILENAME.jpg" alt="Short description" style="display: block;" loading="lazy" /></a>
    -->
    <a href="/images/blog/Post4/Dalai%20Lama%20request.jpeg" class="lightbox" data-gallery="travel" style="display: block; border-bottom: 0;"><img src="/images/blog/Post4/Dalai%20Lama%20request.jpeg" alt="Email reply from the Dalai Lama's office saying he had already left Dharamshala" style="display: block;" loading="lazy" /></a>
    <a href="/images/blog/Post4/Travel%20summary%202026.jpg" class="lightbox" data-gallery="travel" style="display: block; border-bottom: 0;"><img src="/images/blog/Post4/Travel%20summary%202026.jpg" alt="Trip Summary for my 2026: 43,129 km, 4 countries, 25 cities and 75 days away" style="display: block;" loading="lazy" /></a>
  </div>
</div>

<h3>My phone is now just a phone (and an occasional doomscroll device)</h3>

One of the main reasons I got a Google Pixel back in 2022 was that it had one of the best cameras of any smartphone out there at the time. Then, in late 2025, I finally caved and got myself a digital camera (a Fujifilm, to be more precise). The level of control I have with it far exceeds anything I could create with my smartphone. Why a Fujifilm? Fuji has spent years perfecting its color science, getting digital images about as close as they can get to the look of its old film stocks from decades prior. I read somewhere that Sony is to a graphing calculator what Fuji is to a paintbrush, and I can't phrase it any better. Their cameras have so many physical dials that help you slow down and think about what you're going to shoot before you actually do. Lately, my phone has almost always stayed in my pocket during trips. I realize that I haven't updated my photography page in quite some time, some of the pictures from my camera should make it onto the site next year when I get the time.

<h3>Doing some quick age math</h3>

I turned 25 this year, which 21yo me would've called hella old, or some sort of intermediate crossing point into unc status (I still maintain that the official entry is at 30, but I'll probably keep pushing that back). I also remind myself that I'm not the only one going this way:

<ul>
  <li>The youngest Millennials will turn 30 by the end of this year, which is kinda sad to think about
    <ul style="margin: 0.3em 0;">
      <li>Mostly because, that sets the stage for the oldest Zoomers to start entering their 30s</li>
    </ul>
  </li>
  <li>Another scary realization: the last of the 2000s kids will become adults by the end of next year</li>
</ul>

<h3>Closing out and mic drop</h3>

If 2027 turns out anything like 2026, I'll count myself lucky. I've pushed myself to lock in and get this out before the year ends, so now I'll go and try enjoying the dying moments of 2026.

<hr style="margin: 3em 0;" />
<p style="text-align: center;"><i>Fin.</i></p>

<script>
  document.querySelectorAll(".post-tag").forEach(tag => {
    tag.addEventListener("click", function () {
      const value = encodeURIComponent(this.dataset.tag);
      window.location.href = `/blog/?q=${value}`;
    });
  });
</script>