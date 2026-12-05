---
layout: post
title: What types can tell us about scientific workflows
description: Physical units, component assumptions, and the challenge of putting individually correct tools together.
date: 2026-11-20 09:00:00 -0500
topic: Program synthesis
preview: true
published: false
---

Two components can accept the same kind of array and still disagree about what the numbers mean. Units, coordinate systems, and physical assumptions all affect whether a composition makes sense.

## Making assumptions visible

Richer types can make some of these assumptions explicit. This opens a useful question: which distinctions help reject invalid combinations early, without making it too costly to construct a workflow?

Checking compatibility is one part of the problem. Establishing that the finished computation satisfies its scientific and numerical requirements calls for additional reasoning about the workflow as a whole.
