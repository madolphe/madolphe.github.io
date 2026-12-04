---
layout: post
title: "[FAKE] Example post: why curiosity drives learning"
date: 2026-11-20 10:00:00
description: Placeholder post — will be replaced by the real first article.
tags: learning curiosity
categories: placeholder
toc:
  sidebar: left
---

> **Placeholder.** This post is fake content to preview the blog layout. It will be replaced by the real article.

## Introduction

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curiosity is often described as a drive to reduce uncertainty — but is that the whole story? Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

## A bit of math

Learning progress can be written as the decrease of prediction error over time:

$$
LP(t) = \left| \, \bar{e}(t - \tau) - \bar{e}(t) \, \right|
$$

## Some code

```python
def learning_progress(errors, window=10):
    old, new = errors[-2 * window:-window], errors[-window:]
    return abs(sum(old) / window - sum(new) / window)
```

## Conclusion

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
