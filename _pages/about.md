---
permalink: /about/
title: "About"
layout: collection
author_profile: true
classes: wide
---
<style>
  .about-container {
    display: flex;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 40px;
    max-width: 1100px;
    width: 100%;
    margin: 0 auto;
  }

  .about-text {
    width: 65%;
    max-width: 700px;
    line-height: 1.6;
    font-size: 1.1em;
  }

  .about-figure {
    display: flex;
    flex-direction: column;
    align-items: center;
    max-width: 210px;
  }

  .about-caption {
    margin: 8px 0 4px;
    font-size: 0.85em;
    color: #666;
    text-align: left;
  }

  .about-media {
    position: relative;
    width: 210px;
    height: 320px;
    cursor: pointer;
  }

  .about-media img,
  .about-media video {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    margin: 0;
    border-radius: 0 !important;
  }

  .about-media video {
    opacity: 0;
    pointer-events: none;
    object-fit: contain;
    background: black;
  }

  .about-media:hover video,
  .about-container:has(.snowboard-trigger:hover)
  .about-media video {
    opacity: 1;
  }

  .research-highlight,
  .snowboard-trigger {
    color: #174C87;
  }

  .research-highlight {
    font-weight: 500;
  }

  .snowboard-trigger {
    cursor: pointer;
    border-bottom: 1px dotted;
  }

  /* Dark mode */
  body.dark .research-highlight,
  body.dark .snowboard-trigger {
    color: #82B1E0;
  }

  body.dark .about-caption {
    color: #aaa;
  }

  /* Mobile */
  @media (max-width: 768px) {
    .about-container {
      flex-direction: column;
      align-items: center;
      text-align: left;
    }

    .about-text {
      width: 90%;
    }
  }
</style>


<div class="about-container">
  <div class="about-text">
    <p id="about">
        I am a NeuroAI researcher at the Donders Institute who is curious about curiosity: what drives us to engage with the unknown? To understand how we go <span class="research-highlight">from seeing to seeking</span>, I let humans and artificial agents explore gamified environments, and study how their beliefs about the world shape what they choose to find next. In a parallel line of research, I ask how the brain learns what to expect from the visual world, using deep neural networks to study how <span class="research-highlight">contextual (un)predictability</span> shapes neural responses in mouse visual cortex.
<br><br>
        During my <a href="/thesis/">PhD</a>, I used generative AI to reconstruct visual experiences from brain activity. Before that, I obtained double master’s degrees in artificial intelligence and cognitive neuroscience, both cum laude. Outside the lab, I keep finding new things to fall in love with. Lately, it's been music, but winter is still reserved for <span class="snowboard-trigger"
  onmouseenter="document.querySelector('.about-media video').play()"
  onmouseleave="document.querySelector('.about-media video').pause()">
  snowboarding</span>.
  </p> 
  </div>
<figure class="about-figure">
  <div class="about-media"
    onmouseenter="this.querySelector('video').play()"
    onmouseleave="this.querySelector('video').pause()"
    onclick="const v = this.querySelector('video');
             v.muted = !v.muted">

    <img class="about-img"
      src="/assets/images/SB.jpeg">

    <video class="about-img"
      loop muted playsinline preload="auto"
      onloadedmetadata="this.playbackRate = 1.5">
    <source
      src="{{ '/assets/images/SB.mp4' | relative_url }}"
      type="video/mp4">
    </video>

  </div>
  <figcaption class="about-caption">
    Winter &lt;3
  </figcaption>
</figure>

</div>