---
layout: default
title: "Did I Do This? — AI, Tools, and the Blur Between"
permalink: /blog/did-i-do-this-ai-tools-and-the-blur-between/
tags: [technology, life]
---

<!-- Back Button (Top Left) -->
<div style="margin: 2em 0 1em 0;">
  <a href="{{ '/blog/' | relative_url }}" style="color: #49bf9d; font-size: 1.1em; font-weight: 500; text-decoration: none;">
    ← Back
  </a>
</div>

<!-- Post Metadata -->
<div class="post-meta">
  <span>February 15, 2026</span> &nbsp;•&nbsp;
  <span class="post-tags">
    {% for tag in page.tags %}
      <span class="pill post-tag" data-tag="{{ tag }}">{{ tag }}</span>
    {% endfor %}
  </span>
</div>

<br />
<h1 style="text-align: center;">Did I Do This? — AI, Tools, and the Blur Between</h1>

<p style="text-align: center; font-size: 1.2em; color: #888; margin-top: -0.5em;">
  <i>Reflections on AI, technology, and originality in my work</i>
</p>

<!-- start -->

2026 marked a lotta firsts for me in the world of AI:

<h3>Outsourced Logic</h3>
For one, it is the year I finally admitted to myself that I may never write another line of code from scratch again. I spent most of 2024 fighting to start coding on my own, only using AI when it was a particularly long task or at a problem that I was completely stuck on. Somewhere along the way though, I threw in the towel and decided to start any coding-related task I had with an LLM prompt. Not that I don't know what I'm doing, though. I spent most of the last 2 years of my undergrad coding in C, days when StackOverflow or some other obscure corner of the internet was my only hope of getting an update to an error. In my current job however, I realized that on the occasions that I _am_ required to code, an AI-generated code will do the job well enough (and _much_ faster) as long as I understand enough to debug it. It may not be the most optimized, but writing performance optimized code no longer affects my job anymore, thankfully.

<h3>Daddy Gemini Told Me, So It’s True</h3>
I think we're approaching something I like calling the "Looks Legit to Me" era, the point of blind trust where we stop fact-checking AI-generated results, and assume all responses to be accurate by default. Just reading the AI response to each Google search result satisfies most people, and no one bothers to look deeper or verify sources anymore.

<h3>Fingers Lie Now :(</h3>
Another shift this year was losing the ability to distinguish an AI-generated image from a real image. Up to this point, I was fairly confident in my ability to recognize the presence of AI in an image. The era of looking at people's fingers in a picture to determine this eclipsed sometime in 2024 or early 2025, but there were still a few dead giveaways - maybe text, positioning of body parts, shadows, etc. But lately, the only way I've been able to tell whether an image is AI from an Instagram post is by going through the comments and relying on those with better eye for AI (<i>A-Eye</i>, if I may). 
Recently, I came across a purportedly AI-generated photo taken on the night of Super Bowl LX. Despite people online flagging multiple things that were seemingly wrong with the picture, I still couldn't confidently decide whether it was AI-generated or not.

<!-- Quote image -->
<div class="blog-image">
  <img src="/images/blog/Post3/Superbowl_LX.jpeg" alt="Superbowl_LX" />
</div>

<hr style="margin: 3em 0;" />

<h3>"Wow, is this photo unedited?"</h3>
One favorite self-conflict I keep coming back to is,

"What is a photo?"

The famous Marques Brownlee quote and the question that I've been battling with for the past few years - how much are you allowed to modify a picture before you call it AI, edited, or completely fake?
Is it okay to magic erase that annoying pole in the corner of your otherwise perfect picture and say it's still a real photo?
What about adjusting brightness, contrast, or color grading it in post?
These are questions I find myself thinking about often, as I enjoy taking pride in saying a photo I took is 'unedited'. But I also have to consider - if I decrease the exposure, adjust the white balance, or increase the shutter speed _before_ I take the picture, does that count as taking an edited photo? Certainly, it can't be called 'natural', as its simply not something the human eye perceives naturally. In that case, every deep space photo ever taken must be categorized as 'fake' as most colors we see are corrected in post-processing.
To content myself, I've established a few ground rules for calling a photo I take 'unedited':
1. The photo must be of a real event that happened in real and single instant in time: To better clarify, overlaying multiple images, or anything similar to the Google 'Add Me' feature - definitely edited
2. You are allowed to adjust any setting in the camera (exposure triangle, color grading, white balance, etc.) _before_ you take the image and still call it an unedited photo
3. Once you take the photo, the only change you are allowed to make if you still want to claim that its unedited is a crop or rotation

Of course, you are allowed to completely disagree with my logic, after all this is just a super-subjective take by a total amateur. I've simply set these rules for myself, and no one else needs to feel any obligation to comply. 

Another take I have is to simply view photography as an art, and not as a "did it really look like that" check. Any method to create an image should be okay, since we aren't treating it as a true-to-life event anyway. I find it a lot harder to think along these lines however, since like I said before, I take pride in claiming that I captured the moment without altering how it looked later. I still wrestle with some demons on this though, since I know the only 'real' unedited photo is the one taken exactly as the human eye sees it, with no changes in brightness, exposure, shutter speed, aperture, or anything else.

<h3>I swear this was all me guys</h3>
As AI-generated as you make think this text is based on the em dash in the title, I can wholeheartedly assure you it's not. I write all posts myself (for better or for worse).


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