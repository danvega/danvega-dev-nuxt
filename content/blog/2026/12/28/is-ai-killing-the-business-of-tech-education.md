---
title: "Is AI Killing the Business of Tech Education?"
slug: is-ai-killing-the-business-of-tech-education
description: "I still watch programming videos and love teaching developers. But would I count on selling books and courses to make a living in the age of AI?"
author: "Dan Vega"
tags:
  - AI
  - DevRel
  - YouTube
date: "2026-12-28T19:00:00.000Z"
cover: is-ai-killing-the-business-of-tech-education.png
published: true
---

During Udemy's Black Friday sale in 2014, I bought 5 courses for $10 apiece. A year later, one of the courses in that sale was mine.

In October of 2016, I wrote an article titled [How I Made $20,000 in my Sleep](/blog/made-20000-sleep). How's that for a clickbait title? 😂

I spent about 45 days working nights and weekends on my first Spring Boot course. I recorded the whole thing on my iPhone in my home office. In May of 2016, I released my second course, this one on Groovy.

By the time I wrote that article, my first course had been out for 10½ months. Between the two courses, I'd made $20,007.

![My Udemy revenue report showing $20,007 in lifetime earnings on October 4, 2016](/images/blog/2016/10/04/udemy_milestone_20k_2-1024x688.png)

I was pretty proud of that $20,000. I loved my full-time job and had no plans to quit, but it got me thinking. If I could make that much working nights and weekends, what could I do with 40 hours a week?

I think it's worth having a backup plan even when you love your job. If you lost yours tomorrow, maybe you'd find a similar job somewhere else, change industries or go to work for your family. For the better part of a decade, I figured I could always make a living selling courses online.

I don't believe it anymore.

That might sound a little odd coming from a guy who just spent almost 4 hours teaching Spring Boot on YouTube. But that course is free. I can tell you how many views it has. I have no idea how many people would've paid for it.

## Black Friday 2026

My friend Mark Shust has spent almost 8 years teaching Magento development full time through [M.academy](https://m.academy/). He recently [wrote about what AI has done to his business](https://x.com/MarkShust/status/2137587082402857338).

Mark said he used to gross as much in one Black Friday week as he earned in 6 months as a developer. This year's sale brought in about a week's pay. When he polled his students, they were still rating his courses 4.9 or 5 out of 5.

Mark says M.academy is staying open. Starting January 1, he's putting his energy into building Marko Commerce.

I've made money creating courses and writing a book. I never built a business around either one. I had a full-time job and a paycheck coming in every couple of weeks. Mark went out and did what I always thought I could do.

I went back and read the advice I gave everyone at the end of my 2016 article.

> With the big Black Friday sale around the corner you will want to be a part of that.

That hit a little differently after reading Mark's post.

Mark also shared an article by Mathias Schäfer called [The Death of Web Development Education](https://molily.de/web-dev-education/). If you have a few minutes, I'd encourage you to read it. I recognized a lot of names in there.

One of them was Axel Rauschmayer, who writes about JavaScript and TypeScript. [Axel wrote](https://2ality.com/) that he earned enough from book sales to live on in 2024. By 2026, that income had dropped to zero.

I was curious about Udemy, so I went digging through [its 2025 annual report](https://www.sec.gov/Archives/edgar/data/1607939/000160793926000034/udmy-20251231.htm). Compared with 2024, consumer revenue fell 9% and enterprise revenue grew 6%. One reason Udemy gave for the drop in consumer revenue was that fewer people were buying individual courses.

How much of that can you blame on AI? I have no idea. I can tell you what changed for me.

## I'm Part of the Problem

When I decided to [build a Mac app called Wrap](/blog/building-wrap-mac-app-with-ai-agents) to record and edit my YouTube videos, I knew very little about Swift. Ten years ago, my first stop would've been Udemy. Knowing me, I would've bought 5 courses on Swift and finished 2 of them.

This time I wrote down what I wanted Wrap to do and started building it with coding agents. Whenever I got stuck, I could ask a question about the exact piece of code I was working on. I shipped Wrap 1.0 just 32 days later.

I've recorded enough videos over the years to know when something feels off. At one point Wrap zoomed in 96 times in a 17-minute video. I got dizzy watching my own tutorial. 😂 I didn't need to know a thing about Swift to spot that problem.

What I kept wondering was how many problems I'd missed in the code. [Back in July](/blog/can-you-trust-ai-generated-code), I caught my AI assistant making 3 mistakes in a Spring Boot app. It even wrote a test that passed without testing the thing I'd asked it to. An hour later, I was blown away by the Swift code that same model wrote for my first iOS app. Would I have caught that mistake in Swift?

I'd love to spend an hour going through Wrap's code with someone who's been building Mac apps for 15 years. I bet they'd point out things I never would've thought to ask about. For all I know, that developer has a great course on Udemy. I never even went looking for it.

## Why I'm Still Making YouTube Videos

I just [hit 100,000 subscribers on YouTube](https://www.youtube.com/watch?v=-WlGs-1qoeA), which is still a little crazy to me.

YouTube was never a business for me. I started making videos for a lot of the same reasons I [started this blog back in 2005](/blog/dont-call-it-a-comeback). Sometimes I'm excited about something I just learned and I want to share it with you. Other times I've spent half a day figuring something out and I'd like to save you the trouble.

Every once in a while I'd Google a problem I was having and end up on my own blog. Apparently I'd already figured it out once. 😂

I'm going to keep making YouTube videos because I enjoy doing it. YouTube isn't my main source of income. I may even work with a few sponsors next year to help cover the cost of making these videos.

I can spend a whole day making one video. If a handful of developers tell me it saved them hours of frustration, that's a day well spent.

If I depended on YouTube to support my family, I'd have one more question. Can I afford to spend tomorrow making another one just like it?

I still go to YouTube to learn. I may not sit down and go through a 10-hour course anymore, but I love watching other developers write code. Have you ever watched someone solve a problem you've already solved? Halfway through the video, they do something in their IDE and you have to rewind.

_Wait a minute. How did you just do that?_

In my [Spring Boot 4 Crash Course](/blog/spring-boot-4-crash-course), we built a website for a made-up conference called VegaCon. We needed to refresh the GitHub information for 35 speakers. Doing that one speaker at a time took 22.8 seconds.

Go ahead and click a button in an application and count to 23. That's a long time to sit there wondering if you clicked the button.

Now I have your attention and we can talk about virtual threads. We used them to fetch speaker information concurrently. In that demo, the refresh took 3.4 seconds.

![VegaCon's dashboard showing the refresh for 35 speakers took 3.4 seconds with virtual threads](/images/blog/2026/12/02/vegacon-github-refresh.jpg)

Two questions in the 2026 Stack Overflow Developer Survey caught my attention.

- [Where do you turn for answers?](https://survey.stackoverflow.co/2026/community/data/answers) About 70% of respondents included an AI agent in their top 3.
- [What influences what you learn next?](https://survey.stackoverflow.co/2026/community/data/community-skills) Respondents could pick up to 3 sources. About 26% picked YouTube or video creators and 13% picked AI tools or chatbots.

Maybe you had no intention of learning about virtual threads when you sat down to watch a Spring Boot video. Now you're thinking about a slow page in your own application. You spend the afternoon working through it with your coding agent.

I didn't sell you a thing. You went back to work and used something I taught you. As a Spring Developer Advocate, that's a pretty good day at the office.

## The Question I Never Get to Hear

One other thing Mark wrote has stuck with me. His private community has gone quiet.

Back in 2015, I went to [SpringOne](/blog/im-joining-vmware) and sat in a bunch of beginner sessions on Spring Boot. I was there to learn Spring Boot myself. I also paid attention to the questions other developers were asking. Those questions helped me put together my first course.

Fast forward to 2022. I put together a [video on using JSON Web Tokens with Spring Security](https://youtu.be/KYNR5js2cXE). I kept getting the same question. How do I get rid of HTTP Basic and send a username and password in the request body?

I'd done this before, but Spring Security had changed since then. I was stuck on how to get an `AuthenticationManager`. A lot of examples I found online showed how to get one from `AuthenticationConfiguration`.

I reached out to the Spring Security team. Daniel Garnier-Moiroux helped me work through it, and the team recommended creating my own `AuthenticationManager` for that example. I took what I learned and put together [another video](https://youtu.be/UaB-0e76LdQ).

That's one of my favorite parts of [being a developer advocate](/blog/developer-advocate). I get to talk to the developers using Spring and the people building it. If I find myself explaining the same thing to 50 people, it's time to ask the team a question. Why are we making this so hard?

What happens when all 50 of those conversations take place in 50 different IDEs and we never hear about any of them?

That's a pretty good reason for me to get out of my office and go to a Java User Group. Maybe you and your coding agent figured out why your Spring Boot app wouldn't start last Tuesday. I still want to hear about the 3 hours it took you to get there.

What were you trying to do? What did you expect to happen? Where did you get stuck?

That's feedback I can take back to the Spring team. Maybe we're missing an example in the reference documentation. Maybe the error message could tell you exactly how to fix the problem. Or maybe we need to change the way something works in Spring.

If we can fix it there, the next developer never has to go looking for my video.

## Would I Do It Again?

My good friend Nate Schutta and I wrote a book called [Fundamentals of Software Engineering](https://fundamentalsofswe.com/). In June, I got my hands on the [Korean edition](/newsletter/spring-modulith-florida-jugs-and-a-korean-book-launch). We even got to write a special foreword for it. Holding that copy in my hands was one of the coolest experiences I've had as an author.

Earlier this year, Nate and I spent 8 hours with a room full of developers at DevNexus. We talked about how the fundamentals we covered in the book apply to building software with AI. I [described it at the time](/newsletter/the-road-show-confoo-devnexus-and-on-to-javaone) as a little therapy session for all of us. We also gave a 1-hour version of the talk to a standing-room-only crowd.

![Developers at our standing-room-only session at DevNexus in Atlanta](/images/newsletter/2026/03/09/devnexus_sro.jpg)

Would I write that book again? Absolutely. If you asked me what I got out of writing it, we'd be talking for quite a while before we got around to royalties.

## Who Pays for All of This?

Is AI killing tech education? No. I still learn from other developers and I have every intention of continuing to share what I learn with you.

Is AI killing the **business** of tech education? For some independent instructors and authors, I think it already has. I wouldn't count on book and course sales to support my family.

Part of my job as a developer advocate is to help you be successful with Spring. If a free video I made helps you solve a problem at work, that's a win for both of us.

Now put me back in front of my Mac working on Wrap. Somewhere out there is a Swift instructor who could've taught me a whole lot about building Mac apps. How good would that course have to be for me to put Wrap aside and spend the next 10 hours watching it?

When I pictured myself teaching full time, I thought about how many more courses I could make. I never gave much thought to whether the guy who bought 5 courses on Black Friday would still be buying them.

I was that guy.

I went back and looked at that screenshot one more time. In August of 2016, I made $3,607.30 on Udemy. That's a really good month when you have a paycheck coming in every 2 weeks.

It's a completely different conversation when that **is** your paycheck.

I'm curious how you're learning these days. What's the last thing you learned from another developer on YouTube? And when was the last time you spent your own money on a technical book or course?

Happy Coding,  
Dan
