---
title: "I Shipped Two Apps Last Week"
slug: "i-shipped-two-apps-last-week"
date: "2026-12-14"
description: "MCP Rig and Release Party are both out. Plus the last Spring Office Hours of 2026 and four new videos on Spring AI 2.1, MCP and Amazon Ergo."
tags: ["MCP", "Spring AI", "Java", "AI"]
newsletter: true
published: true
---

Happy Monday and welcome to another edition of the newsletter.

Last week was a fun one. I shipped two apps in the same week. One is a tool for developers. The other is a party game. Let's get into it.

## Two Apps, One Week

### MCP Rig

If you use more than one AI client, you know the pain. Claude Desktop, Claude Code, Cursor, Codex and Gemini CLI each keep their own MCP config file. I never knew which servers were running. Worse, my API keys were sitting in plain text in hidden JSON files.

So I built MCP Rig. It's a free, open source Mac app for managing every MCP server on your machine.

- It scans 11 AI clients and shows every server in one list.
- It finds plaintext secrets and moves them into the macOS Keychain.
- It has a catalog of servers you can browse and install.
- It has a Playground where you can test tools, OAuth flows and raw JSON-RPC traffic.

The first time I ran it, I was surprised how many tokens were hiding in my configs. Give it a try and see what it finds on yours.

[![MCP Rig](/images/newsletter/2026/12/14/mcp-rig.jpg)](https://getmcprig.com)

[**Get MCP Rig**](https://getmcprig.com) (free and [open source on GitHub](https://github.com/danvega/mcprig))

### Release Party

This one is just for fun. Release Party is a party guessing game for people who build tech.

You hold your iPhone to your forehead and your friends shout clues. Tilt down when you get it, and the card is Merged. Tilt up to pass, and it's Rolled back. The countdown runs like a pipeline: Build, Test, Deploy, then Ship it. Every round ends with its own release notes.

I wanted a game the whole room could play at a meetup or a conference. Not just developers, but designers, product people and folks in data and AI too. Seven packs are free. More packs go deep on one subject, from Java and Spring to Generative AI. There are no ads, no accounts, and nothing leaves your phone.

[![Release Party](/images/newsletter/2026/12/14/release-party.jpg)](https://apps.apple.com/app/id6843851393)

[**Get Release Party on the App Store**](https://apps.apple.com/app/id6843851393)

If you run a meetup, try it at your next one. Then hit reply and tell me how it went.

### Everything I'm building

People ask me what I'm working on all the time. So I put it all in one place. My projects page has my apps, my developer tools, my books and my shows, with the story behind each one.

[**See all my projects**](/projects)

## Spring Office Hours

**Live today: 2026 Year in Review and a Developer Gift Guide.** This is the last Spring Office Hours of 2026. DaShaun and I go live at 1 PM Eastern. We'll look back at a big year for Spring and Java, share our favorite episodes, and see how our 2026 predictions held up. Then we'll close with a holiday gift guide for the developer on your list. Bring your own picks to the live chat. [Watch live on YouTube](https://www.youtube.com/watch?v=7Dqv3E2-ZYI). Can't make it live? It will be in the podcast feed soon after. You can also see what's coming up on the [Spring Office Hours schedule](https://springofficehours.io/schedule).

**Last week: Discover Spring AI Agent with Sébastien Deleuze.** Spring AI Agent is brand new, and Sébastien walked us through it. If you watched my agent team video, this is the perfect follow-up. [Watch the replay](https://www.youtube.com/watch?v=PwSIpTFf5m8).

## New Video: Build a Stateless MCP Server with Spring AI 2.1

The latest MCP spec dropped sessions. Every request now stands on its own. That means you can run your MCP server on more than one instance without sticky sessions.

In this video I explain why sessions hurt, then build a coffee ordering server with Spring AI 2.1. One tool even asks you for your size and milk before it places the order. And yes, I test it in MCP Rig on camera.

:YouTube{id=af0i5p_dits}

[Grab the code on GitHub](https://github.com/danvega/mcp-coffee-orders)

## New Video: From Chat Memory to Sessions in Spring AI 2.1

Chat memory works great for short conversations. But what happens when the conversation gets long? Spring AI 2.1 adds a new Session API to help.

In this video I cover short-term memory, compaction and recall. You'll see how to keep a long conversation going without blowing up your context window.

:YouTube{id=q1NpIQLP-uI}

[Grab the code on GitHub](https://github.com/danvega/session-memory)

## New Video: Amazon Ergo + Spring AI

Amazon Ergo is new, and I wanted to see how easy it is to use from Spring AI. The answer: pretty easy. In this video I build a small Spring Boot app that talks to Ergo using the Converse API.

:YouTube{id=S3zLNSg8vb0}

[Grab the code on GitHub](https://github.com/danvega/spring-ai-ergo)

## New Video: Nano Banana 3

Have you ever asked an AI to fix one small part of an image, and it changed everything else too? Nano Banana 3 can edit one part of an image and leave the rest alone. In this video I show you how.

:YouTube{id=WP0mTztX9lI}

## Upcoming Speaking

I'll be at CodeMash on January 12 running **Spring AI in Practice**, a hands-on workshop for Java developers. See everywhere I'll be on my [speaking page](/speaking). If you're there, come say hi!

## Until Next Week

That's it for this week. Go build something fun.

I hope you enjoyed this newsletter installment, and I will talk to you in the next one. If you have any questions for me or topics you would like me to cover please feel free to reply to this email or reach out to me on [Twitter](https://twitter.com/therealdanvega).

Happy Coding,  
Dan Vega  
[https://www.danvega.dev](https://www.danvega.dev/)
