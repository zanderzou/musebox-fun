---
title: "Find the First Broken Motion Frame in a Musebox Extension"
description: "Inspect several frames across the seam and locate whether the object shifts at the join or later in the extended motion."
publishDate: "2026-12-22"
updatedDate: "2026-11-27"
category: "Practical Guides"
readTime: "2 min read"
answer: "Inspect several frames across the seam and locate whether the object shifts at the join or later in the extended motion."
keywords: ["Find the First Broken Motion Frame in a Musebox Extension","How do I locate a motion jump that appears just after the join in an already-rendered Musebox clip"]
accent: "blue"
sources:
  - name: "Musebox public AI video generator overview"
    url: "https://musebox.ai/ai-video-generator/"
  - name: "Adobe Premiere Help on trimming around an edit"
    url: "https://helpx.adobe.com/premiere/desktop/edit-projects/trim-clips/about-trim-mode.html"
---

When the two frames at the join look close but the clip still jolts, look a few frames farther into the extension. Musebox describes an Extend feature for eligible clips. This check starts with a result already available to you and uses a separate editor with frame-by-frame playback.

<img src="/assets/editorial-musebox-extension-find-the-first-broken-motion-frame.webp" alt="Two filmstrip panels showing a fictional adult in orange holding the same lantern at different heights and framings." width="1672" height="941" loading="lazy" decoding="async" style="max-width:100%;height:auto;" />

The illustrated lantern gives you an object to follow through a framing change. The task is to locate when its position stops fitting the action.

## Record three points around the seam

1. Watch the transition at ordinary speed and mark where something seems to jump.
2. Step from a frame just before the join to the first incoming frame. Note one object edge against a fixed landmark, such as the lantern's rim beside the balcony rail.
3. Step into the first part of the extension and mark the first frame where the rim changes position without a matching hand movement. Adobe's Premiere trim guide describes viewing and adjusting each side of an edit one frame at a time.

A stable pair at the join with a jump several frames later points you to the incoming movement. A position change exactly at the seam calls for a closer look at the selected cut frames.

## Try the smallest repair on a copy

If the original motion still reads and the problem lasts briefly at the seam, test a nearby cut point and watch the whole transition at speed. If the lantern continues to shift or the hand's movement becomes unclear, end the shorter cut before the break. Keep the original result alongside your edit so you can compare the exact motion later.
