---
layout: post
title: When smaller data does not mean faster computation
description: Why a compact representation is only part of the story—and why the operations that follow matter just as much.
date: 2026-12-03 09:00:00 -0500
topic: Scientific computing
preview: true
published: false
---

A compressed representation can save memory while making a particular operation more expensive. To understand its value, we need to look at both the representation and the computation built around it.

## Start with the next operation

For a numerical solver, storing the state is only one step. Updating it may create intermediate data, require a different layout, or introduce approximation error. A useful comparison therefore asks what happens across the computation, rather than looking only at the size of the stored input.

This leads to a practical question: which representation makes the full sequence of operations efficient, while preserving the accuracy the simulation needs?
