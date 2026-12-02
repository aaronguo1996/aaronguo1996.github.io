---
layout: page
title: research vision
permalink: /statements/
description: Efficient, reliable scientific software through abstract representations and AI reasoning.
nav: false
nav_order: 4
---

My research brings together abstract representations and AI reasoning to help automate the construction of scientific software. The goal is to make complex simulations easier to build, more trustworthy, and more efficient to run.

{% include research_overview.liquid %}

{% include research_questions.liquid direction="representations" title="Efficient data structures and algorithms" %}

High-fidelity simulations require large amounts of data and computation. I study compact representations and algorithms that operate on them. The challenge is to reduce computational cost while preserving the accuracy needed for scientific discovery.

{% include research_questions.liquid direction="workflows" title="Trustworthy scientific workflow automation" %}

Scientific workflows combine tools with different physical assumptions, interfaces, and numerical behavior. I study how AI and program synthesis can help assemble these components and reason about their compatibility. Ensuring correctness, diagnosing errors, and understanding numerical accuracy remain central challenges.

{% include research_questions.liquid direction="execution" title="Scalable execution" %}

Workflows that combine numerical solvers and AI models must share limited computing resources. I study how to coordinate their execution under changing workloads and memory demands. The challenge is to account for dependencies, data movement, and heterogeneous hardware while making effective use of available resources.

These directions are closely connected: data representations influence how computations can be parallelized, and execution constraints shape which algorithms are practical. Together, they support a longer-term vision of automated, reliable scientific computing.
