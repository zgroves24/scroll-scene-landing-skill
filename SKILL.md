---
name: scroll-scene-landing
description: Use when building, redesigning, or auditing a landing page with 3D objects, generated motion assets, scroll-scrubbed scenes, cinematic hero sections, product proof, or complex web animation.
---

# Scroll Scene Landing

## Overview

This skill helps turn a landing page into a product-truth-first scroll scene. The goal is not a generic animated portfolio. The goal is a fast, credible page where motion makes the product easier to understand and believe.

## Core Principle

One strong product object beats a page full of decorative effects. If the 3D scene can be removed without losing meaning, the scene is decoration, not communication.

## Use With

Use the local project instructions first, then layer this skill on top. Pair it with:

- a frontend/design-taste skill for layout, typography, and anti-template discipline
- a motion skill for timing, easing, and scroll choreography
- a product or brand skill for truth, positioning, and asset constraints
- browser or Playwright QA for screenshots, canvas checks, mobile checks, and performance proof

## Design Read

Before creating assets or code, write one sentence:

`This scene proves that the product helps the user _____.`

If the sentence is vague, stop and rewrite the concept. Do not generate motion until the proof sentence is clear.

Then define:

- Product object: phone, dashboard, physical product, map, timeline, stack, workspace, machine, or environment.
- User emotion: relief, control, speed, precision, trust, status, delight, or confidence.
- Scroll beats: pain -> clarity -> proof -> action.
- First proof moment: what the visitor sees before they are asked to believe the claim.

## Scene Patterns

Pick one, not several:

- **Device Command Object:** a real product screen becomes a spatial object, then separates into layers that explain value.
- **Exploded Product View:** a physical or digital product opens into meaningful parts, not random shards.
- **Priority Map:** scattered inputs organize into one obvious next action.
- **Control Room:** the product sits inside a simplified operating environment where status and decisions become visible.
- **Before/After Transformation:** a messy state resolves into an ordered product state through scroll progress.

## Hard Bans

- Fake UI unless it is clearly labeled as concept art.
- Product screenshots reshaped into unnatural rectangles.
- Generated motion that contradicts the real product.
- Decorative 3D with no product proof.
- Autoplaying heavy MP4s that lag on scroll.
- Scroll scenes that hide the CTA below an oversized hero.
- Generic AI-purple glow, template bento sections, or cinematic effects unrelated to the product.
- Claiming the page is ready without desktop and mobile visual proof.

## Workflow

1. **Asset Inventory**
   - Find real product screenshots, recordings, logo files, existing page code, brand assets, and any approved reference visuals.
   - Reject old, fake, distorted, or off-brand assets before layout begins.
   - For device proof, preserve the real device or screenshot shape through every compositing step.

2. **Concept Lock**
   - Write the proof sentence.
   - Pick one primary object.
   - Sketch the first three scroll beats in plain language.
   - Set a generation budget before using paid tools.

3. **Generate Or Build The Object**
   - Prefer deterministic 3D or web animation when the object can be built locally with Three.js, React Three Fiber, Spline-style embeds, WebGL, CSS, or SVG.
   - Use generation tools only for visual material that would be slow or expensive to model manually.
   - Generate still/keyframe directions before motion.
   - Review contact sheets before generating longer clips.
   - Stop when the failure is directional. More variants do not fix a bad concept.

4. **Integrate The Scroll Scene**
   - Put the scene inside the first viewport or immediately after it, with a hint of the next section visible.
   - Tie animation to scroll progress with GSAP ScrollTrigger, Motion, CSS scroll timelines, R3F camera interpolation, or a similar controlled system.
   - Isolate scroll and 3D code in a client-only leaf component when using a server-rendered framework.
   - Animate transforms, opacity, material uniforms, and camera values. Avoid animating layout properties.

5. **Handle Video And Frames**
   - If MP4 scrubbing is laggy, extract a lightweight image sequence and preload nearby frames.
   - Compress assets aggressively.
   - Avoid huge uncompressed frame dumps.
   - Use masks and gradients only to blend scenes. Audit top and bottom boundaries so no hard visual edge appears.

6. **Copy Architecture**
   - First viewport: literal product/category signal plus one human value sentence.
   - Scroll beats: one message per beat.
   - Keep copy concrete. Abstract hooks need an immediate consequence or product proof.
   - Do not let visual spectacle delay the first clear explanation of what the product does.

7. **Accessibility And Fallback**
   - Respect `prefers-reduced-motion`.
   - Provide a high-quality static fallback, not a blank canvas.
   - Keep text readable over motion with scrims, contrast checks, and stable layout.
   - Ensure keyboard navigation and CTAs remain reachable.

8. **QA Before Delivery**
   - Run the page locally.
   - Capture desktop and mobile screenshots.
   - For canvas/video scenes, verify nonblank pixels and correct framing.
   - Check first viewport fit, CTA visibility, text overlap, horizontal overflow, and mobile layout.
   - Check performance for jank, late-loading blank states, and oversized media.

## Spend Rules

- Paid generation starts only after concept lock.
- Still/keyframe first, motion second.
- Three prompts maximum before review.
- Track prompt, model/tool, duration, cost or credits, and output path.
- Do not buy more credits to solve a weak concept.

## Tutorial Pattern To Reuse

Many 3D scroll-page tutorials follow the same useful pattern:

1. Codify taste rules.
2. Generate or build one strong animated product object.
3. Place it under or inside the hero.
4. Reveal two or three text beats while the object changes.
5. Optimize playback if scroll scrubbing lags.
6. Fix mask and gradient boundaries visually.
7. Deploy only after visual and performance proof.

Do not copy stale toolchains from tutorials. The exact AI model, IDE, or video generator changes. The workflow is the reusable part.

## Pressure Tests

Reject the output if any of these would pass:

- Could this same page sell any generic AI product?
- Would the target user understand the product before being impressed by the animation?
- Can the 3D scene be removed with no loss of meaning?
- Does any product screenshot look distorted?
- Did paid generation start before the key visual direction was approved?
- Did the page get called ready without desktop and mobile proof?
