---
title: "Free Spring Boot 4 Crash Course: Build a Real App"
slug: spring-boot-4-crash-course
description: "A free Spring Boot 4 crash course on YouTube. In 3 hours 44 minutes you build VegaCon, a real conference app, and learn what's new in Spring Boot 4."
author: "Dan Vega"
tags:
  - Spring Boot
  - Spring Boot 4
  - Java
keywords:
  - spring boot 4 crash course
  - spring boot 4 tutorial
  - learn spring boot 4
  - spring boot 4 course
  - what's new in spring boot 4
  - spring boot 4 project
  - spring framework 7
date: 2026-12-02T09:00:00.000Z
published: true
cover: spring-boot-4-crash-course.png
video: https://www.youtube.com/embed/ABEEqNEGc7w
github: https://github.com/danvega/vegacon
---

How do you learn a new major version of Spring Boot? You can read the release notes. You can watch a dozen short videos, one per feature. Or you can build one real app and meet each feature when the app needs it.

That last one is the idea behind my new Spring Boot 4 crash course. It's free on YouTube, and it's out today.

In this post I'll cover what the course teaches, who it's for, the app you build, and how the 18 modules fit together.

::GitHubRepo{url="https://github.com/danvega/vegacon"}
Get the code for VegaCon, the app you build in the course.
::

## What the Spring Boot 4 Crash Course Covers

The course runs 3 hours 44 minutes. It starts at [start.spring.io](https://start.spring.io) with a brand new project. It ends with a working conference app that has security, tests, observability, and a faster startup.

Along the way you'll learn:

- Spring Boot 4's modular starters
- Postgres with Docker Compose, Flyway, and Spring Data JDBC
- Jackson 3 and server-rendered pages with JTE
- Spring Security 7 and a call for papers with validation and problem details
- Testing with Testcontainers
- Typed configuration and lazy JDBC connections
- Null safety with JSpecify and NullAway
- HTTP interfaces, plus `@Retryable` and `@ConcurrencyLimit` from Spring Framework 7, for calling GitHub
- Virtual threads
- Built-in API versioning
- Observability with OpenTelemetry and Grafana
- Spring Data AOT and the JDK's AOT cache
- A bonus module on Spring AI

The app is tested with Java 27 and Spring Boot 4.2.0.

## Who This Course Is For

This course is for Java developers who have built something with Spring Boot before and want to learn what's new in Spring Boot 4. If you're on Spring Boot 3 today, this is the tour I'd want before an upgrade.

You don't need to know every feature going in. Each module introduces one idea and puts it to work in the app right away.

You will need:

- JDK 27
- Docker, running
- Your IDE
- An OpenAI API key, only for the Spring AI bonus

If you're upgrading an existing app rather than starting a new one, read my [Spring Boot 3 to 4 migration guide](/blog/spring-boot-3-to-4-migration) too. The course teaches the new features. The migration post shows what breaks and how to fix it.

## What You Build: VegaCon

VegaCon is the website for a made-up developer conference. The conference isn't real, but the app is.

It has a schedule, speaker pages, a call for papers, and an organizer dashboard. Speakers log in and submit talks. Organizers accept or reject them. There's a versioned API for the schedule and an optional AI chat that answers questions from the real schedule.

![The VegaCon schedule page, with talks for conference day 1 laid out in three rooms](/images/blog/2026/12/02/vegacon-schedule.jpg)

Building one app means every feature solves a real problem. You don't add virtual threads because they're on a list. You add them because refreshing every speaker from GitHub one at a time is slow. In the course that refresh drops from 22.8 seconds to 3.4 seconds.

![The organizer dashboard after refreshing 35 speakers from GitHub with virtual threads in 3.4 seconds](/images/blog/2026/12/02/vegacon-github-refresh.jpg)

You also get to see the pieces work together. The talk submission form uses validation and problem details. Security decides who can submit. Tests prove it works. Grafana shows you what happened.

![The Submit a talk form showing validation errors for a description that is too short](/images/blog/2026/12/02/vegacon-submit-a-talk.jpg)

## How the Course Works

You type the small parts that teach. You copy the rest from the repo. Nobody needs to watch me type CSS.

Every coding module has a start branch and an end branch in the [VegaCon repo](https://github.com/danvega/vegacon). Want to skip ahead to testing? Check out `09-start` and go. Get stuck halfway through a module? Compare your code against the end branch.

To run the finished app, clone the repo and start it with the Maven wrapper:

```bash
git clone https://github.com/danvega/vegacon.git
cd vegacon
./mvnw spring-boot:run
```

Spring Boot's Docker Compose support starts Postgres and Grafana for you. Flyway creates the tables. The sample data loads on the first run. Open `http://localhost:8090` and you have a conference.

Once it's running, try the API versioning yourself:

```bash
curl -i http://localhost:8090/api/schedule
curl -i -H 'API-Version: 2' http://localhost:8090/api/schedule
curl -i http://localhost:8090/api/v2/schedule
```

Version 1 shows one speaker per talk and sends headers saying it's going away. Version 2 shows every speaker on a talk. A version in the URL wins over the header.

## The 18 Modules

Here's the full path, with the start time of each module in the video.

### Getting Started

1. **Course Introduction** (0:00)
2. **Modular Starters and Your First App** (15:02)
3. **The Repo and Your First Endpoint** (30:31)

### Data and the Web

4. **Postgres, Flyway and Spring Data JDBC** (42:29)
5. **Sample Data and a Real Schedule** (1:00:39)
6. **Web Pages with JTE** (1:10:35)

### Security, Forms and Tests

7. **Security** (1:25:52)
8. **Submit a Talk** (1:41:04)
9. **Testing** (1:53:42)

### Making It Solid

10. **Configuration** (2:09:10)
11. **Null Safety** (2:18:43)
12. **Calling GitHub** (2:28:30)
13. **Virtual Threads and Performance** (2:42:27)
14. **API Versioning** (2:51:57)

### Production and Beyond

15. **Spring AI (Bonus)** (3:05:14)
16. **Observability** (3:17:10)
17. **Spring Data AOT** (3:26:58)
18. **Conclusion** (3:38:04)

The last technical module is a good place to finish. With Spring Data AOT and the JDK's AOT cache, VegaCon's startup goes from 2.0 seconds to 0.7 seconds.

## Go Deeper on Any Module

The course moves fast on purpose. If one topic grabs you, I've written about most of them in more depth:

- [Spring Boot 4 Modularization: Fix Missing Auto-Configuration](/blog/spring-boot-4-modularization)
- [Jackson 3 in Spring Boot 4](/blog/jackson-3-spring-boot-4)
- [Null Safety in Spring Boot 4](/blog/spring-boot-4-null-safety)
- [HTTP Interfaces in Spring Boot 4](/blog/http-interfaces-spring-boot-4)
- [Native Retry Support in Spring Boot 4](/blog/spring-boot-4-native-retry-support)
- [First-Class API Versioning in Spring Boot 4](/blog/spring-boot-4-api-versioning)
- [OpenTelemetry with Spring Boot 4](/blog/opentelemetry-spring-boot)
- [Spring Data AOT Repositories](/blog/spring-data-aot-repositories)

## Start With One Module

You don't have to block out an afternoon. Watch the first two modules and build your first Spring Boot 4 app. If you like the pace, keep going. If you only care about virtual threads, check out `13-start` and jump straight to 2:42:27.

I recorded the whole course in [Wrap](/blog/building-wrap-mac-app-with-ai-agents), the Mac app I built for recording coding tutorials.

The video is at the top of this post, and the code is at [github.com/danvega/vegacon](https://github.com/danvega/vegacon).

Happy Coding
