# Scroll Scene Landing Skill

A public Codex/agent skill for building landing pages with 3D objects, generated motion assets, scroll-scrubbed scenes, cinematic hero sections, and product-proof-first animation.

The skill is tool-agnostic by design. It does not assume a specific IDE, model provider, or video-generation platform. It focuses on the reusable workflow:

- lock the product proof before generating motion
- build one strong object instead of many decorative effects
- integrate the object into a controlled scroll scene
- optimize video or frame-sequence playback
- verify desktop, mobile, performance, and fallback behavior before delivery

## Install

Copy `SKILL.md` into your agent skills directory as a skill named `scroll-scene-landing`.

Example layout:

```text
skills/
  scroll-scene-landing/
    SKILL.md
```

## When To Use

Use it when a landing page includes:

- 3D hero objects
- generated video or image assets
- scroll-scrubbed animation
- product screenshots composited into a scene
- WebGL, Three.js, React Three Fiber, GSAP ScrollTrigger, Motion, Spline-style embeds, or CSS scroll timelines

## Why It Exists

AI-generated landing pages often fail in the same ways:

- animated scenes are visually impressive but meaningless
- generated assets contradict the real product
- product screenshots get distorted
- heavy MP4s lag during scroll
- the first viewport hides the actual value proposition
- mobile and reduced-motion fallbacks are treated as afterthoughts

This skill makes those failures explicit and blocks them before a page is called ready.

## Publication Notes

This repository intentionally avoids project names, private paths, personal names, account details, proprietary product claims, and private asset references.
