---
title: "From Chat Memory to Sessions in Spring AI 2.1"
slug: spring-ai-session-memory
description: "Spring AI 2.1 replaces chat memory with sessions. Store every message in Postgres, control what the model sees with compaction, and recall old turns."
author: "Dan Vega"
tags:
  - Spring AI
  - Spring Boot
  - Java
keywords:
  - spring ai session memory
  - spring ai session api
  - spring ai chat memory
  - SessionAdvisors
  - spring ai compaction
  - spring ai 2.1
date: 2026-12-09T09:00:00.000Z
published: true
cover: spring-ai-session-memory.png
video: https://www.youtube.com/embed/q1NpIQLP-uI
github: https://github.com/danvega/session-memory
---

<!-- Dan: keywords are my best guess, not research. Run blog-seo-optimize once the prose is settled. -->

<!-- Dan: the cover is YouTube's own thumbnail (1280x720, upscaled). The export in ~/Downloads (spring_ai_session_memory_thumbnail.jpg) is a different design from what's live. Swap in a 1920x1080 export if you have one. -->

A model on its own only predicts text. What turns it into an agent is the harness around it: the loop, the tools, the memory, the permissions and the checks. Spring AI 2.1 ships a new building block for that harness, and it changes how memory works.

If you've used chat memory in Spring AI, you're going to want to read this. Chat memory is deprecated in 2.1. The replacement is the Session API, ported from the community Spring AI Session project. A lot of it will feel familiar. A few habits change.

In this post I'll explain how session memory differs from chat memory, then build a small Spring Boot app that stores conversations in Postgres. We'll add compaction so the model only sees recent turns, and a recall tool so it can still find the older ones.

::GitHubRepo{url="https://github.com/danvega/session-memory"}
Follow along with the complete working example.
::

## A Model Has No Memory

This is the one fact everything else rests on. A Large Language Model (LLM) has no memory. Every call starts from nothing.

If a model seems to remember you, that's because your app sent the earlier conversation along with your new question. So memory in Spring AI means one thing: deciding what to send each time.

Session is the new way to make that decision.

## Why Chat Memory Is Going Away

Here's a quick look at what we had. Chat memory stores a flat list of messages for each conversation ID. `MessageWindowChatMemory` keeps the last N messages. When the list gets too long, the old messages are deleted. Not hidden. Deleted.

One setting, `maxMessages`, decides both when to trim and what to keep.

Chat memory is deprecated in Spring AI 2.1, and it goes away in Spring AI 3.0 in early 2027. If you want a refresher on how it worked, I covered it in [Implementing Chat Memory](/blog/spring-ai-chat-memory) back in 2024.

<!-- Dan: the 3.0 timing ("early 2027") is from the video. Worth a link to a primary source if there is one. -->

## Session Memory in Four Ideas

I like to think of a session as a notebook your app never erases. There are four ideas to hold on to.

1. **The log.** Every message gets written down in the notebook, and you never erase anything.
2. **The view.** Before each call, your app copies part of the notebook into the prompt. The view is all the model sees.
3. **Compaction.** When the copy gets too long, compaction drops in a bookmark that says which pages to copy from now on.
4. **Recall.** The old pages stay in the notebook. If the model needs something from an old page, a recall tool lets it search for it.

The [Spring AI 2.1 release post](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now) by Christian Tzolov and the [session documentation](https://docs.spring.io/spring-ai/reference/api/session.html) go deeper on each of these.

## Create the Project

Head over to [start.spring.io](https://start.spring.io) and create a Maven project. Session shows up there from Spring Boot 4.2 on, and 4.2.0 brings in Spring AI 2.1.0. I'm using JDK 27, but JDK 17 works too.

Add these dependencies:

- **Spring Web** for the REST endpoints
- **OpenAI**, or whichever model you want to talk to
- **PostgreSQL Driver** for the database
- **Docker Compose Support**, so Spring Boot starts Postgres for you
- **JDBC AI Session Repository**, which stores sessions in a database

The session starter is the new one. In your `pom.xml` it looks like this:

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
```

This should work the same with any model. The JDBC starter needs a data source to start, which is why we pick a database up front.

## A Chat With No Memory

Before adding sessions, let's prove the model forgets. Here's a plain controller that sends one message and returns the reply:

<!-- Dan: this no-memory version isn't in the repo. It's the repo's ChatController with the session lines taken out, matching what you typed in the video. -->

```java
@RestController
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @PostMapping("/chat")
    public String chat(@RequestBody String message) {
        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}
```

Send "My name is Dan" and it replies "Nice to meet you, Dan." Then ask "What's my name?" and it tells you it doesn't know your name.

That's not a bug. Your app has to build memory in, and that's what session memory is for.

## Configure the JDBC Repository

Set your OpenAI API key, then add one more property. This is the gotcha I want you to catch early.

The schema setting defaults to embedded, the same way it does in other parts of Spring. That works for an embedded database like H2. Postgres isn't embedded, so the session tables never get created. Set `initialize-schema` to `always`:

```yaml
spring:
  application:
    name: session-memory
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
    session:
      repository:
        jdbc:
          initialize-schema: always
```

Start the app and look in the database. You'll see three new tables: `ai_session`, `ai_session_event` and `ai_session_index`. That's the schema that holds every event in the log.

Each row in the event table is a `SessionEvent`, a typed entry in a session's log. A message event wraps a regular Spring AI message.

## Add the Session Advisors

Now we wire sessions into the `ChatClient`. This is the part that confused me a little at first.

```java
@RestController
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient.Builder builder, SessionService sessionService) {
        this.chatClient = builder
                .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
                .build();
    }

    @PostMapping("/chat/{sessionId}")
    public String chat(@PathVariable String sessionId, @RequestBody String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(SessionAdvisors.session(sessionId))
                .call()
                .content();
    }
}
```

`SessionAdvisors` is plural for a reason. It looks like one advisor, but `build()` returns a `List<Advisor>` with two of them:

- **`SessionMemoryAdvisor`** runs on every model call. It writes in the notebook and makes the copy for the prompt.
- **`SessionTurnAdvisor`** runs once per question. It decides when to compact.

You set them up once as default advisors. They know how to load and save history, but not whose history. That's the session ID's job.

`SessionAdvisors.session(sessionId)` adds no advisor. It only passes the ID along to the two advisors above, so they use this conversation's log. You could pass it the long way as an advisor param, but I prefer this shorter form.

There's no default session, on purpose. A shared one would mix up different users' conversations. Leave the session out and the call throws.

### Where the session ID comes from

In this demo the session ID comes from a path variable. That's fine for a demo, but anyone could guess someone else's ID. In a real app, get it from something like Spring Security. Pull the user from the security context and use that.

## Test Separate Sessions

With the app running, send a few requests. I used an `.http` file in IntelliJ, but curl works too:

```bash
curl -X POST localhost:8080/chat/chat-1 -H 'Content-Type: text/plain' \
  -d "My name is Dan. Reply in one short sentence."
curl -X POST localhost:8080/chat/chat-1 -H 'Content-Type: text/plain' \
  -d "What's my name? Reply in one short sentence."
```

The second call answers "Dan," because it's the same session. Change `chat-1` to `chat-2` and ask again. It has no idea. Everything keys off the session ID.

Here's what one question looks like from start to finish. First the user message is saved. Then the history is loaded and the model is called. When the reply comes back, it gets saved too.

I found that order out by accident. My OpenAI account ran out of credits, and every call failed. The table still had the user messages. No answers. The log tells you exactly what happened.

You can watch the log as you go:

```bash
docker compose exec postgres psql -U myuser -d mydatabase \
  -c "select seq, session_id, event_type, message_type, left(message_content, 60) from ai_session_event order by seq;"
```

Every conversation lives in one table. The session column keeps them apart, and the sequence keeps them in order.

## Add Turn-Based Compaction

You can run sessions without compaction. But the view would keep growing, and you'd send the whole conversation on every call. Compaction puts some order on that.

Compaction is the old `maxMessages` from chat memory, split into two jobs:

- **The trigger** decides when to compact. Spring AI ships a `TurnCountTrigger`, a `TokenCountTrigger` and a `CompositeCompactionTrigger`, and you can write your own.
- **The strategy** decides what the model keeps seeing. `WindowCompactionStrategy` keeps the last few turns or events.

A turn is one user message plus everything until the next one, tool calls included.

Here's a controller that compacts once the view holds more than three turns and keeps the last three:

```java
@RestController
public class CompactionController {

    private final ChatClient chatClient;

    public CompactionController(ChatClient.Builder builder, SessionService sessionService) {
        this.chatClient = builder
                .defaultAdvisors(SessionAdvisors
                        .builder(sessionService)
                        .compaction(new TurnCountTrigger(3), WindowCompactionStrategy.builder().lastTurns(3).build())
                        .build()
                )
                .build();
    }

    @PostMapping("/compact/{sessionId}")
    public String chat(@PathVariable String sessionId, @RequestBody String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(SessionAdvisors.session(sessionId))
                .call()
                .content();
    }
}
```

I used tiny numbers so we can watch it happen. In a real app you'd go higher, something like a trigger of 20 and a window of 10. You can also add a summarizer to the strategy, so old turns become a short summary instead of dropping out.

Now run five turns against one session:

1. "My name is Dan."
2. "I live in Cleveland."
3. "I love pizza."
4. "What city do I live in?" It answers Cleveland. The view now holds more than three turns, so compaction runs after this reply.
5. "What's my name?" It says it doesn't know.

Look at the event table and you'll see a new `COMPACTION` event. It covers turn one and keeps turns two through four. Turn one is still in the table. The model just doesn't see it anymore.

## Recall Older Messages

So what if the model needs something from an old page? That's what the recall tool is for. Here's the full controller:

```java
@RestController
public class RecallController {

    private final ChatClient chatClient;

    public RecallController(ChatClient.Builder builder, SessionService sessionService) {
        this.chatClient = builder
                .defaultSystem("""
                        Older parts of this conversation may be hidden from you.
                        If the user refers to something you can't see, use the conversation_search tool before answering.
                        Search with single keywords separated by commas, like: hotel, booked
                        """)
                .defaultAdvisors(SessionAdvisors.builder(sessionService)
                        .compaction(new TurnCountTrigger(3), WindowCompactionStrategy.builder().lastTurns(2).build())
                        .sessionIdInToolContext(true)
                        .build())
                .defaultTools(SessionRecallTools.builder(sessionService).build())
                .build();
    }

    @PostMapping("/recall/{sessionId}")
    public String chat(@PathVariable String sessionId, @RequestBody String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(SessionAdvisors.session(sessionId))
                .call()
                .content();
    }
}
```

There are three new pieces here.

**`SessionRecallTools`** gives the model a `conversation_search` tool. It searches the whole log, including turns that compaction dropped from the view.

**The system prompt** matters more than it looks. You don't decide when a tool gets called. You give the model tools, and the model decides. Without this prompt, the model doesn't know older turns may be hidden, so it never searches.

**`sessionIdInToolContext(true)`** solves a quiet problem. Tools never see advisor params, so the session ID has to reach the tool another way. This puts it in the tool context of every call.

Now run five turns:

1. "I booked the Hotel Aurora for my trip."
2. "I'm flying out on Friday."
3. "I want to try a good ramen place."
4. "Remind me to pack a charger." Compaction runs after this reply.
5. "What hotel did I book?"

The hotel is only in turn one, and turn one is out of the view. Last time, the model just said it didn't know. This time it calls `conversation_search` with "hotel" and answers: you booked the Hotel Aurora.

One tip from the repo: the search matches literal phrases. "hotel, booked" is two keywords. "hotel booked" is one phrase. That's why the system prompt asks for single keywords separated by commas.

## Before You Ship This

A few things are worth knowing before this goes to production.

**Recall searches by keyword, not meaning.** If you need semantic search over past conversations, that's why the vector store memory advisor sticks around.

**Sessions expire, but nothing deletes them for you.** Sessions get an expiration date, 60 days by default. Call `SessionService.deleteExpiredSessions(Instant)` from a scheduled task to clean them up.

<!-- Dan: I confirmed deleteExpiredSessions(Instant) in the 2.1.0 jar but couldn't confirm the 60-day default. It's from the video. -->

**There's no in-memory fallback.** If you skip the JDBC starter, Spring AI won't quietly fall back to in-memory sessions. You can declare an `InMemorySessionRepository` bean yourself for tests and demos. The repo has one commented out in `SessionMemoryApplication`. It loses everything on restart, and two app instances won't share it. Don't take it to production.

**Session IDs need to come from somewhere you trust.** The demo uses a path variable with no checks. Use your security context in a real app.

## Moving From Chat Memory

If you have code using chat memory today, it still works in 2.1. But it's deprecated, so start planning the move to session memory before Spring AI 3.0.

What I like about sessions is the flexibility. You get typed events in a database. The whole conversation is there, but you don't load a thousand events into every prompt. Compaction keeps the view small, and the recall tool still reaches everything else.

Clone the [repo](https://github.com/danvega/session-memory) and run the requests in `requests.http` from top to bottom. Then raise the trigger to 20 and the window to 10, and see how long a real conversation runs before the first `COMPACTION` row shows up.

Happy Coding
