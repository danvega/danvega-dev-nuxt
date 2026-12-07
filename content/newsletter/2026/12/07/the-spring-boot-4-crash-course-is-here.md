---
title: "The Spring Boot 4 Crash Course Is Here"
slug: "the-spring-boot-4-crash-course-is-here"
date: "2026-12-07"
description: "My free Spring Boot 4 course is finally out. Plus four new videos, a release party with Phil Webb, and a live show on Spring AI Agent."
tags: ["Spring Boot", "Java", "Spring AI", "Wrap"]
newsletter: true
published: true
---

Happy Monday and welcome to another edition of the newsletter.

This is a big one for me. I've been working on something for a long time, and it's finally out. Let's get into it.

## The Spring Boot 4 Crash Course Is Out

The Spring Boot 4 Crash Course is live on YouTube. It's free.

I started building the app for this course back in September. Since then I've planned it, rewritten the agenda more than once, built every branch and recorded every module. It's the biggest thing I've made this year, and I'm really proud of how it turned out.

The hardest part was deciding how much to code together and how much to prepare ahead of time. We still need to learn this stuff. Typing the code yourself is how a lot of it sticks. But I also get it. In a world with coding agents, nobody wants to watch a 10-hour course.

So we type together when a new idea shows up for the first time. The rest is ready to go, and I walk you through it. I think I found a good balance.

:YouTube{id=ABEEqNEGc7w}

### One real app, start to finish

Most courses jump from one small demo to the next. I didn't want that. In this course you build one app the whole way through.

The app is VegaCon, a conference site. It has a schedule, speakers, talk submissions, logins for speakers and organizers, and even an AI assistant. It's the kind of app you'd build at work, so every feature shows up for a reason.

It runs on Spring Boot 4.2 and Java 27.

### What's inside

The course has 18 modules and runs just under four hours:

1. Course Introduction
2. Modular Starters and Your First App
3. The Repo and Your First Endpoint
4. Postgres, Flyway and Spring Data JDBC
5. Sample Data and a Real Schedule
6. Web Pages with JTE
7. Security
8. Submit a Talk
9. Testing
10. Configuration
11. Null Safety
12. Calling GitHub
13. Virtual Threads and Performance
14. API Versioning
15. Spring AI (Bonus)
16. Observability
17. Spring Data AOT
18. Conclusion

You'll learn the basics if you're new to Spring. If you already know Spring Boot 3, you'll see what changed in 4: the modular starters, Spring Security 7, Jackson 3, null safety with JSpecify, API versioning and more.

### Follow along, or jump in anywhere

Every module has a start branch and an end branch in the repo. The start branch has a short README with the steps for that module and the code you need. When you're done, the next start branch is the answer.

So you can code along from module 2. Or you can skip ahead to the topic you care about and pick up from that branch.

[Get the code on GitHub](https://github.com/danvega/vegacon)

### Thank you

The response so far has been amazing. Over 18,000 views in the first five days. Thank you to everyone who watched, liked, commented and shared it.

If you watch it, I'd love to hear what you think. Hit reply and tell me which module helped you the most, or what you'd like me to go deeper on next.

## Spring Office Hours

**Spring Boot 4.2 Release Party with Phil Webb.** Spring Boot 4.2 is out, and that means it's time for another release party. DaShaun and I sat down with Phil Webb to talk about what's new in this release. If you're upgrading, this one is worth your time. [Listen here](https://share.transistor.fm/s/99b20b22).

**Live today: Discover Spring AI Agent with Sébastien Deleuze.** Spring AI Agent is brand new, and today we get to talk about it with Sébastien. DaShaun and I go live at 1 PM Eastern. If you watched my agent team video below, this is a great chance to go deeper and ask your own questions. [Watch live on YouTube](https://www.youtube.com/watch?v=PwSIpTFf5m8). Can't make it live? It will be in the podcast feed soon after.

## New Video: RestTemplate Is Deprecated

Speaking of Spring Boot 4.2, `RestTemplate` is now deprecated. If your app still uses it, this video shows you how to move to `RestClient`.

I start with a small package tracker that talks to a fake carrier API with `RestTemplate`. Then I upgrade it to Spring Boot 4.2 and work through the warnings one step at a time. That includes timeouts, error handling and tests.

:YouTube{id=gh7i3FKmubk}

[Grab the code on GitHub](https://github.com/danvega/resttemplate-to-restclient)

## New Video: Your AI Chatbot Needs a Bouncer

If you put a chatbot on your site, people will ask it anything. Write my homework. Plan my trip. Every one of those questions costs you money.

In this video I build a booking bot for a dental office. I put a guard in front of the chat model that checks each question first. Off-topic questions get turned away fast and cheap. Real questions go through to the model.

:YouTube{id=vRv4k2y_XAY}

[Grab the code on GitHub](https://github.com/danvega/off-topic-guard)

## New Video: Streaming in Java with Virtual Threads

Stream Source is a new experimental project you can add from start.spring.io. It gives you a simple way to stream data in plain, blocking Java code. No reactive types. Just a loop on a virtual thread.

In this video I stream live Wikipedia edits to the browser with Server-Sent Events. When the browser hangs up, the connection to Wikipedia closes too.

:YouTube{id=UVYkfc7t04E}

[Grab the code on GitHub](https://github.com/danvega/stream-source-live-edits)

## New Video: Your First AI Agent Team in Java

VegaCon shows up again here. This time it gets a program committee made of AI agents.

I use Spring AI Agent to build a review board for conference talk submissions in four steps. First, one reviewer. Then a panel of reviewers working in parallel. Then a chair who makes the call. Last, the team pauses and waits for a human organizer before anything is final.

:YouTube{id=mpobq_3ITaA}

[Grab the code on GitHub](https://github.com/danvega/vegacon-program-committee)

## Hello, Wrap!

Wrap 1.0 came out last week. I also recorded a full walkthrough of how I use it.

Fun fact: I recorded and edited every module of the Spring Boot 4 course in Wrap. All 18 of them.

:YouTube{id=Z6ZdR_uaUw8}

The launch price of $79 ends this Thursday, December 10. After that it goes back to $99.

[Get Wrap for $79](https://thatsawrap.video/pricing)

## Until Next Week

That's it for this week. Go build something with Spring Boot 4.

I hope you enjoyed this newsletter installment, and I will talk to you in the next one. If you have any questions for me or topics you would like me to cover please feel free to reply to this email or reach out to me on [Twitter](https://twitter.com/therealdanvega).

Happy Coding,  
Dan Vega  
[https://www.danvega.dev](https://www.danvega.dev/)
