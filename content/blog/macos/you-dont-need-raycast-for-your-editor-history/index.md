---
title: You Don't Need Raycast for Your Editor History
time: 2026-12-12
tags:
  - macOS
lang: en
---

<script setup>
import UsageHistory from './UsageHistory.vue'
import ActivityMonitor from './ActivityMonitor.vue'
import LatestRelease from './LatestRelease.vue'
</script>

<LatestRelease owner="illusionaries" repo="OmniHistory" />

I purchased my first MacBook in October, 2024, and I have been using Raycast since 2024-11-01 08:48:30.869 (UTC+8), according to Raycast Wrapped.

Among the 6,253 invocations:

<UsageHistory />

Well this is hilarious:

- You can toggle system appearance with **Spotlight**
- You can open apps like "Ghostty.app" and "Activity Monitor.app" with **Spotlight**
- You can look up dictionary definitions with **Spotlight**
- You can search files with **Spotlight**

The **ONLY** thing Spotlight cannot do is to Search Recent Projects (for VSCode, and Zed), and even this, for Raycast, is actually implemented by an extension (actually this feature is why I began using Raycast in the first place).

How much memory does it cost?

<ActivityMonitor />

😕 Can't say that's a lot, WeChat is much worse than this, but...

Plus, I'm getting a little bit of aesthetic fatigue about the Raycast UI, and I don't need any of the AI features.

![Raycast](./raycast.png)

Then why not just use Spotlight?

Introducing **OmniHistory**, a simple and lightweight app that indexes your recent editor workspaces, plus agent session history, directly into Spotlight, using **Core Spotlight (`CSSearchableIndex`)**.

![Spotlight with OmniHistory](./omni-dark.png)

We (mostly Gemini 4 Neon, to be honest) specifically optimized memory usage. OmniHistory comes with three parts:

- A frontend settings UI: only starts when you need to change settings
- A background daemon: watches file paths and initializes indexing
- A ephemeral worker: spawn by the daemon, indexes, submits to Spotlight, and then exits

Only the daemon kept running, and it uses around 2–3 MB of memory 😄.

![Daemon memory usage](./omni-settings.png)

I'm still re-familiarizing myself with Spotlight (its a bit slow...), and maybe I will go back to Raycast or its alternatives some day, if I find Spotlight not satisfying. But it works (for now) 🎉!
