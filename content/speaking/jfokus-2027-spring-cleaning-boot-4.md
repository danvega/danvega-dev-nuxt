---
slug: jfokus-2027-spring-cleaning-boot-4
title: "Spring Cleaning: What Boot 4 Lets You Delete"
published: true
date: "2027-02-08"
conference: Jfokus 2027
conferenceUrl: https://www.jfokus.se/
location: Stockholm, Sweden
description: "A tour of the code and libraries Spring Boot 4 lets you remove, from Spring Retry and Feign to custom versioning filters, with a clear upgrade path."
---

It is now more important than ever to stay up to date and patched on open source software. If you are upgrading to Spring Boot 4 there's a decent chance you're maintaining three or four things that are now unnecessary, and nobody on your team told you.

This is a tour of the release disguised as a demolition. Built-in resilience, so Spring Retry goes. HTTP interface clients, so Feign goes. First-class API versioning, so that filter someone wrote in 2021 goes. RestTestClient, so a pile of test scaffolding goes. Along the way we'll hit the additions you can't delete your way into: JSpecify null safety, Jackson 3, modular auto-configuration and the features it quietly turns off, plus the smaller changes that are easy to miss and quietly useful.

You'll leave with fewer dependencies to patch, less code to maintain, and a working plan for the upgrade.

## What You'll Learn

- Built-in resilience with @Retryable and @ConcurrencyLimit, so Spring Retry can go
- HTTP interfaces as a replacement for Feign clients
- API versioning in the framework instead of custom filters
- RestTestClient for simpler test setup
- JSpecify null safety and what it means for your code
- Jackson 3 and the new tools.jackson packages
- Modular auto-configuration and the starters that changed
- A clear upgrade path from Spring Boot 3 to 4
