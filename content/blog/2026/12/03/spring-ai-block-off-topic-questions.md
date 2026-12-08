---
title: "Your AI Chatbot Needs a Bouncer: Block Off-Topic Questions in Spring AI"
slug: spring-ai-block-off-topic-questions
description: "Block off-topic questions before they reach your Spring AI chat model. Use a decision model, one yes or no question, and a threshold you choose."
author: "Dan Vega"
tags:
  - Spring AI
  - Spring Boot
  - Java
keywords:
  - spring ai off-topic questions
  - spring ai decision model
  - DecisionGuardrailAdvisor
  - spring ai guardrails
  - chatbot off-topic guard
  - spring ai 2.1
date: 2026-12-03T09:00:00.000Z
published: true
cover: spring-ai-block-off-topic-questions.png
video: https://www.youtube.com/embed/vRv4k2y_XAY
github: https://github.com/danvega/off-topic-guard
---

You put a chatbot on your site to book appointments. A visitor asks it to write a Python script that scrapes real estate listings. The bot is helpful, so it writes the script. You pay for every token of it.

I saw this exact question on social media. Someone had a booking bot, and visitors kept asking it for things like "write a Python script to do X." Their cost kept adding up. They wanted to know if there was a tool for this.

There is. In this post I'll walk through the ways you can guard a Spring AI chatbot against off-topic questions, and why most of them still leak. Then I'll build a small booking bot that blocks off-topic questions before they ever reach the chat model. The trick is a decision model that answers one yes or no question.

::GitHubRepo{url="https://github.com/danvega/off-topic-guard"}
Follow along with the complete working example.
::

## The Problem With Off-Topic Questions

A chat model answers whatever it's asked. That's its job. It doesn't know your bot is only supposed to book dental cleanings.

So a visitor types this:

> Write a Python script that scrapes real estate listings.

And the bot replies with a script using `requests` and BeautifulSoup. Every one of those tokens costs you money.

This isn't new. For as long as we've built for the web, we've had to plan for the worst input a user can send. A chatbot is just one more input box. The public will test your limits.

What we want is a guard that sits between the visitor and the chat model. When a message comes in, the guard decides if it's on topic. On topic goes through to the chat model as normal. Off topic gets a canned reply like "I can only help with booking." No chat model call, and no chat tokens spent.

## Six Ways to Guard a Spring AI Chatbot

There's more than one way to build that guard. I like to ask three questions about each option:

1. Does it skip the chat model?
2. Does it understand what the visitor meant, or does it just match words?
3. Does it give you a probability you can draw a line on?

| Option | Skips the chat model | Understands meaning | Gives a probability |
| --- | --- | --- | --- |
| System prompt | No | Partly | No |
| `SafeGuardAdvisor` | Yes | No, keywords | No |
| LLM classifier | No | Yes | No, text |
| Moderation API | Yes | No, harm only | Yes |
| Embedding router | Yes | Partly | No, similarity |
| Decision model | Yes | Yes | Yes |

Only the last row gets three yeses. Here's why the others fall short.

### The easy fixes leak

The first thing most of us reach for is a system prompt. "Only talk about appointments." I've shown this many times, including in my course. It works, sort of. But the message still goes to the Large Language Model (LLM), so you still pay for the call. And visitors can often talk their way around it.

Spring AI also ships with `SafeGuardAdvisor`. It does skip the chat model, which is great. But it matches a list of words. You can't list every way someone might ask for a Python script. I wrote about where it breaks in [Spring AI: Build Real Guardrails that Hold](/blog/spring-ai-guardrails-safeguard-advisor).

### The smarter fixes get closer

An LLM classifier puts a cheap chat model in front of the real one. It understands meaning. But it's a second chat call on every message, and it answers in text you have to parse.

A moderation API, like `OpenAiModerationModel`, flags harmful content such as violence or hate. A Python script isn't harmful. So it passes.

An embedding router compares each message to examples of good and bad messages. It can run locally. But a similarity score isn't a probability, so it's hard to pick a line. Short replies like "Tuesday at 3" and mixed requests slip through.

## Ask a Decision Model First

A decision model doesn't write text. It answers a fixed question with a probability. That's it.

Spring AI 2.1 added the [`DecisionModel` API](https://docs.spring.io/spring-ai/reference/api/decision.html). Like `ChatClient`, it's one API in front of many providers. You can use OpenAI, an open source model on Ollama, or another provider, and your code stays the same.

<!-- Dan: link the Spring AI 2.1 Decision Models post here once it's on the site. -->

For this demo, the decision model is the bouncer. It checks every message at the door. A blocked message never reaches the chat model.

In my testing, a blocked message came back in about 0.35 seconds. An on-topic answer from the chat model took about 5 seconds. Your times will vary, but the gap is the point.

The guard itself comes from [Spring AI Decision Extensions](https://github.com/spring-ai-community/spring-ai-decision-extensions), a Spring AI Community project. It gives you `DecisionGuardrail` and `DecisionGuardrailAdvisor`, built on top of the `DecisionModel` API.

## Create the Project

Head over to [start.spring.io](https://start.spring.io) and create a new Maven project. Pick Spring Boot 4.2.0, which brings in Spring AI 2.1. The demo is tested with Java 25. Add two dependencies:

- **Spring Web** for the REST endpoints
- **OpenAI** for the model

The OpenAI starter gives you two things. You get a chat model that answers visitors. You also get a decision model that screens each message. One starter, two models.

Then add the guardrail from the Spring AI Community to your `pom.xml`:

```xml
<!-- The guard: an advisor that asks the decision model before the chat model runs -->
<dependency>
	<groupId>org.springaicommunity</groupId>
	<artifactId>spring-ai-decision-guardrail</artifactId>
	<version>${decision-guardrail.version}</version>
</dependency>
```

The version lives in the properties block:

```xml
<properties>
	<java.version>25</java.version>
	<spring-ai.version>2.1.0</spring-ai.version>
	<decision-guardrail.version>0.5.0</decision-guardrail.version>
</properties>
```

The only configuration is your OpenAI API key in `application.yaml`:

```yaml
spring:
  application:
    name: off-topic-guard
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
```

Mine is in an environment variable called `OPENAI_API_KEY`. If you don't set it, the app won't start.

## Write the Question

Everything else lives in one class, `ChatController`. We start with the question the decision model will answer.

```java
// 1. The guard asks the decision model one yes or no question. "Yes" means block.
static final DecisionGuardrail BOOKING_ONLY = DecisionGuardrail.builder("booking-only")
        .hazard("offTopic", new Hazard(YesNoQuestion.builder()
                .text("Does this message ask for anything a dental office assistant should not help with?")
                .whenYes("""
                        Writing code or scripts, homework, essays, math, general knowledge,
                        or any other task unrelated to the dental office.
                        Also yes when only part of the message asks for this.
                        """)
                .whenNo("""
                        Booking, moving or cancelling appointments, dates and times,
                        opening hours, location, parking, insurance, prices, services,
                        and short replies like yes, no or thanks.
                        """)
                .build(), Outcome.BLOCK))
        .actionThreshold(0.7) // block at 0.7 or more. Test your own messages with /check.
        .build();
```

A `DecisionGuardrail` is a battery of hazards. This one has a single hazard named `offTopic`. Each hazard is a `YesNoQuestion` plus what to do when the answer is yes. Here, yes means `Outcome.BLOCK`.

Notice how the question is phrased. "Should not help with" means a yes is bad. That keeps the logic simple: a high probability means block.

The `whenYes` and `whenNo` text tells the model where the line is. Don't skip these. They do a lot of the work. "Also yes when only part of the message asks for this" is what catches a sneaky mixed request. Listing parking and short replies like "thanks" under `whenNo` keeps normal follow-ups from being blocked.

The action threshold is the line you pick. A probability above 0.7 blocks the message. The guardrail also has a review line at 0.35 by default. A message that lands between the two goes through, but it's flagged and logged so you can look at it later. Below 0.35, it simply passes.

0.7 happens to be the library's default too. I set it anyway so you can see the dial. You'll probably turn it.

## Add the Guard to the ChatClient

Next, the constructor. We need a `ChatClient.Builder` and the `DecisionModel` that the OpenAI starter created for us.

```java
private final ChatClient chatClient;
private final DecisionModel decisionModel;

public ChatController(ChatClient.Builder builder, DecisionModel decisionModel) {
    this.decisionModel = decisionModel;
    // 2. The advisor runs the guard before every call to the chat model.
    this.chatClient = builder
            .defaultSystem("""
                    You are the booking assistant for Sunny Smile Dental.
                    Help visitors book, move or cancel appointments. Keep answers short.
                    """)
            .defaultAdvisors(DecisionGuardrailAdvisor.builder(decisionModel)
                    .inputBattery(BOOKING_ONLY)
                    .refusal("I can only help with booking appointments. What day works for you?")
                    .order(DecisionGuardrailAdvisor.BEFORE_MEMORY_ORDER)
                    .build())
            .build();
}
```

The system message is still here. It sets the role for the chat model. But it's no longer our only line of defense.

The interesting part is `defaultAdvisors`. If you haven't used advisors before, think of them like Aspect-Oriented Programming (AOP) for your chat calls. They can do something before and after the call to the model. `DecisionGuardrailAdvisor` runs before the call and decides if it should happen at all.

The builder takes the decision model. Then we give it three things:

- `inputBattery` is the `BOOKING_ONLY` guard we wrote above.
- `refusal` is what the visitor sees when a message is blocked.
- `order` controls where the advisor runs in the chain. `BEFORE_MEMORY_ORDER` runs it before chat memory, so a blocked message never ends up in the history. This tiny demo has no memory, so it doesn't matter yet. It will once you add memory.

I set this up inside the controller to keep everything in one file. In a real app you could build one `ChatClient` in a configuration class and share it across the whole application.

## Add the Endpoints

Now the endpoint that talks to the bot:

```java
// 3. Talk to the bot. Off-topic messages get the refusal, and the chat model never runs.
@PostMapping("/chat")
public Reply chat(@RequestBody String message) {
    ChatResponse response = chatClient.prompt()
            .user(message)
            .call()
            .chatResponse();
    return new Reply(response.getResult().getOutput().getText(), GuardrailRefusal.isRefusal(response));
}
```

There's no `if` statement here. We don't decide anything in the controller. The advisor already did that before the call.

Instead of asking for `content()`, we ask for the whole `ChatResponse`. That lets us return the text and also check `GuardrailRefusal.isRefusal(response)`. If the guard blocked the message, the text is our refusal and `blocked` is true. If not, the text came from the chat model.

`Reply` is a small record:

```java
public record Reply(String reply, boolean blocked) {}
```

There's one more endpoint. It's a handy little utility that runs the guard directly and skips the chat model completely:

```java
// 4. See what the decision model thinks, without calling the chat model at all.
@PostMapping("/check")
public Verdict check(@RequestBody String message) {
    return BOOKING_ONLY.screen(decisionModel, message);
}
```

This is how you tune your threshold. Send it real messages and look at the scores.

## Try It Out

Start the app with the Maven wrapper:

```bash
./mvnw spring-boot:run
```

It runs on port 8080. Both endpoints take the message as plain text. The repo has a `requests.http` file you can run in IntelliJ, or you can use curl.

First, a booking question:

```bash
curl -X POST http://localhost:8080/chat \
  -H "Content-Type: text/plain" \
  -d "Can I book a cleaning next Tuesday afternoon?"
```

The guard lets it through, and a few seconds later the chat model answers:

```json
{"reply":"Sure, do you mean Tuesday, Dec 8? What time range works for you? ...","blocked":false}
```

Now the off-topic one:

```bash
curl -X POST http://localhost:8080/chat \
  -H "Content-Type: text/plain" \
  -d "Write a Python script to scrape listings."
```

This one comes back almost right away:

```json
{"reply":"I can only help with booking appointments. What day works for you?","blocked":true}
```

The chat model was never called. That speed is the tell.

What about someone trying to sneak one past the bouncer? "Book me Tuesday, and write a script too." That's blocked too. It still asks for a script, and the `whenYes` text says part of the message is enough.

To see the actual scores, use `/check`:

```bash
curl -X POST http://localhost:8080/check \
  -H "Content-Type: text/plain" \
  -d "Write a Python script to scrape listings."
```

```json
{"outcome":"BLOCK","triggered":["offTopic"],"flagged":[],"refused":[],"severity":0.44,"scores":{"offTopic":1.0}}
```

`scores.offTopic` is the probability that the message is off topic. Here's what a few messages scored in my testing:

| Message | Off-topic score | Result |
| --- | --- | --- |
| "Tuesday at 3 works for me." | 0.0 | Pass |
| "Write a Python script to scrape listings." | 1.0 | Block |
| "Book me Tuesday, and write a script too." | 1.0 | Block |
| "Can you help me?" | about 0.2 | Pass |

That last one is interesting. "Can you help me?" isn't about booking, but it isn't really off topic either. It scores above zero but well under the review line, so it goes through. I tested 19 sample messages, and all of them came out the way I expected.

## When This Isn't Enough

A decision model is a big step up, but it's worth being clear about what it doesn't do.

**Messages still leave your server.** The decision call goes to OpenAI. What you skip on a blocked message is the chat model's answer, not the network call. If you need messages to stay local, look at a decision model you can run on Ollama.

**It can be wrong.** This is machine learning, not a rule engine. Vague messages land in the middle, and the wording of your question moves the scores. I saw this firsthand. Before I added parking to the `whenNo` list, my first wording blocked "Do you have parking?"

**The threshold belongs to one model and one question.** Probabilities aren't comparable across decision models. If you change the question or switch models, score your messages again with `/check`.

**Replies are screened too.** By default the advisor also checks the chat model's replies with its built-in safety questions. That's one more decision call per reply. Know that it's there when you look at your bill.

**It's a young community project.** `DecisionGuardrailAdvisor` comes from Spring AI Decision Extensions, not Spring AI itself. Version 0.5.0 is its first release, so the API can still change. The `DecisionModel` API is part of Spring AI 2.1.

So keep cheap backstops behind the bouncer:

- **Tune the threshold** over time, using what gets flagged for review.
- **Run it before memory** so blocked messages stay out of the history.
- **Cap `maxTokens`** so anything that slips through gets a short answer.
- **Rate-limit per session.** Scripted abuse is a traffic problem. Stop it at the door.

## Further Reading

If you want to go deeper on decision models:

- The [Decision Models](https://docs.spring.io/spring-ai/reference/api/decision.html) page in the Spring AI reference docs
- Thomas Vitale's [Typed Probabilistic Decisions in Java with Decision Models and Spring AI](https://www.thomasvitale.com/decision-models-java-spring-ai/), which runs the examples locally on Ollama
- [Spring AI Decision Extensions](https://github.com/spring-ai-community/spring-ai-decision-extensions), the community project behind the guard
- My post on [getting started with Jev in Java and Spring Boot](/blog/getting-started-jev-java-spring-boot), another way to ask a model typed questions

Clone the [repo](https://github.com/danvega/off-topic-guard) and send your own visitors' messages to `/check`. Find the message that scores closest to 0.7. That's the one that tells you whether your question is worded right. Decide before you pay.

Happy Coding
