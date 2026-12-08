---
title: "Stream Source: Streaming in Java with Virtual Threads"
slug: stream-source-virtual-threads
description: "Stream live Wikipedia edits in Spring Boot with Stream Source and virtual threads. A plain while loop, with no WebFlux and no reactive code."
author: "Dan Vega"
tags:
  - Java
  - Spring Boot
  - Spring Boot 4
keywords:
  - stream source java
  - streaming in java with virtual threads
  - stream-source spring boot
  - stream data without webflux
  - server-sent events spring mvc
  - virtual threads streaming
date: 2026-12-04T09:00:00.000Z
published: true
cover: stream-source-virtual-threads.png
video: https://www.youtube.com/embed/UVYkfc7t04E
github: https://github.com/danvega/stream-source-live-edits
---

<!-- Dan: keywords are my best guess, not research. Run blog-seo-optimize once the prose is settled. -->

Did you know you can stream live data in a Spring MVC app with a plain `while` loop? No `Flux`. No callbacks. No WebFlux.

A few years ago that would have been a bad idea. A loop that blocks holds a thread for as long as the stream runs, and platform threads are expensive. Virtual threads changed that. Blocking is cheap now. What Java was still missing was a simple way to read a stream of data in a blocking style. That's the gap Stream Source fills.

In this post I'll explain the problem Stream Source solves, the small API it gives you, and how I used it to stream live Wikipedia edits to the browser from a Spring Boot app.

::GitHubRepo{url="https://github.com/danvega/stream-source-live-edits"}
Follow along with the complete working example.
::

## What Is Stream Source?

Stream Source (`stream-source`) is a small library from the Spring team for streaming data on virtual threads. Rossen Stoyanchev introduced it on the Spring blog on December 1, 2026. His post opens with the idea behind it: "Project Loom and virtual threads (JEP 444) changed the calculus on blocking." Read the whole thing: [Introducing Stream-Source: Virtual-Thread Friendly Data Streaming](https://spring.io/blog/2026/12/01/stream-source-announcement).

A few facts worth knowing up front:

- It's built by the Spring team, but it doesn't need Spring. You can use it in any Java project.
- It has only two dependencies: JSpecify and SLF4J.
- Version 0.8.0 is out today. A 1.0 GA is planned for May 2027.
- Spring AI 3.0 and the MCP Java SDK both plan to build on it for streaming.

The source code lives at [spring-projects-experimental/stream-source](https://github.com/spring-projects-experimental/stream-source).

## The Problem: Reading a Stream Without Going Reactive

With virtual threads you can block, and the JDK takes care of sharing the platform threads underneath. A Spring MVC app gets that without a rewrite. You flip one property and every request runs on a virtual thread. If you're new to this, I covered the basics in [Virtual Threads in Spring Boot](/blog/virtual-threads-spring-boot).

But a lot of what we build today streams. AI apps stream tokens from a model. Model Context Protocol (MCP) servers send Server-Sent Events (SSE). Live feeds push prices, scores, and logs. Java had no simple, standard way to read a stream like that in a blocking style.

So far you had three options:

- **Callbacks.** This is the classic approach. WebSocket clients, messaging, and most client libraries work this way. But if your handler blocks, the producer waits.
- **A queue and your own thread.** You hand each item to a queue and read it on another thread. It works, but now you own all of the plumbing: the queue size, the end of the stream, errors, and shutdown.
- **Reactive with `Flux`.** This works and it scales. But it's a different way of writing code, and it doesn't fit in a blocking application.

Stream Source's answer is a loop.

## The Stream Source API

Here's the loop from the demo app. This is the whole API from the consumer side:

```java
try (Source<Edit> edits = wikipedia.edits()) {   // closing the Source hangs up on Wikipedia
    while (edits.receiveNext()) {          // blocks until Wikipedia sends the next change
        Edit edit = edits.next();
        if (edit.wiki().equals(wiki)) {
            send(out, edit);               // throws when the browser has gone away
        }
    }
}
```

- `receiveNext()` blocks until the next item arrives. It returns `false` when the stream ends.
- `next()` gives you the item.
- `Source` is `AutoCloseable`. The `try` block closes it, and that releases the connection underneath.

On a virtual thread, blocking in `receiveNext()` costs almost nothing.

There are four pieces to the library:

- **`Source`** is the thing you loop over.
- **`AbstractSource`** is how you write your own source. You return the next item, or `null` when there's nothing left.
- **`SourceTask`** lets you skip the class. It takes a lambda that pushes items, runs it on its own thread, and hands you a `Source`. This is what the demo uses.
- **Reactive adapters** bridge to and from Reactive Streams, like a `Flux` or the JDK `HttpClient`.

The queue between the producer and your loop is bounded. That means you get backpressure for free.

## What We're Building: Live Wikipedia Edits

Wikimedia publishes every edit on every wiki as a public stream. It's called [EventStreams](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams_HTTP_Service). You don't need an API key and you don't need to sign in, which makes it perfect for a demo.

The app is a single page. You pick a wiki, press **Start**, and the edits roll in as they happen.

![The Live Edits page streaming English Wikipedia edits](/images/blog/2026/12/04/stream-source-virtual-threads-live-edits.jpg)

Here's how it fits together:

1. A small producer lambda reads the Wikimedia stream one edit per line and hands each edit over.
2. A Spring MVC controller loops over those edits and sends one wiki's edits to the browser as SSE.
3. When you close the tab, the source closes, the producer stops, and the connection to Wikipedia closes.

## Create the Project

Head over to [start.spring.io](https://start.spring.io) and pick Java, Maven, and Spring Boot 4.2.0. Add two dependencies:

- **Spring Web MVC**
- **Stream Source [Experimental]**, in the I/O section

Stream Source on the Initializr adds only the core library. There's no Spring Boot auto-configuration for it, so the app reads the stream itself.

You'll also need the REST client starter. In Spring Boot 4 the web starter doesn't include `RestClient` anymore. Without `spring-boot-starter-restclient`, the app fails at startup because no `RestClient.Builder` bean exists. I wrote more about this change in [Spring Boot 4 Modularization](/blog/spring-boot-4-modularization).

Here are the dependencies in `pom.xml`:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-restclient</artifactId>
    </dependency>
    <dependency>
        <groupId>io.spring.streamsource</groupId>
        <artifactId>stream-source</artifactId>
        <version>0.8.0</version>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Next, turn on virtual threads in `application.yaml`:

```yaml
spring:
  application:
    name: live-edits
  threads:
    virtual:
      enabled: true   # every request runs on a virtual thread, so a blocking loop is cheap
```

That one property is what makes this whole approach work.

The page itself is an `index.html` and a `styles.css` in `src/main/resources/static`. They aren't the fun part, so copy them from the repo. The important line is where the page opens an `EventSource` to our `/edits` endpoint:

```javascript
source = new EventSource('/edits?wiki=' + encodeURIComponent(document.getElementById('wiki').value));
```

## The Edit Record

Each event from Wikimedia is a big JSON object. We only need a few fields, so a record holds them:

```java
public record Edit(String wiki, String title, String user, boolean bot, String type, int sizeChange, String url) {

    static Edit from(JsonNode event) {
        JsonNode length = event.path("length");
        return new Edit(
                event.path("wiki").asString(""),
                event.path("title").asString(""),
                event.path("user").asString(""),
                event.path("bot").asBoolean(false),
                event.path("type").asString(""),
                length.path("new").asInt(0) - length.path("old").asInt(0),
                event.path("meta").path("uri").asString(""));
    }
}
```

The static `from` method turns a `JsonNode` into an `Edit`, so the rest of the code doesn't have to. `JsonNode` comes from `tools.jackson.databind`, which is Jackson 3. That's the default in Spring Boot 4. If that package name is new to you, see [Jackson 3 in Spring Boot 4](/blog/jackson-3-spring-boot-4).

## The Producer: WikipediaClient

This is where Stream Source comes in. `WikipediaClient` builds a `Source<Edit>` with `SourceTask.fromProducer`:

```java
@Component
class WikipediaClient {

    private final RestClient client;
    private final JsonMapper jsonMapper;

    WikipediaClient(RestClient.Builder builder, JsonMapper jsonMapper) {
        this.client = builder
                .baseUrl("https://stream.wikimedia.org/v2/stream")
                .defaultHeader("User-Agent", "stream-source-live-edits-demo/0.1")
                .build();
        this.jsonMapper = jsonMapper;
    }

    public Source<Edit> edits() {
        return SourceTask.fromProducer((Sink<Edit> sink) -> {

            var body = client.get()
                    .uri("/recentchange")
                    .accept(MediaType.APPLICATION_JSON)
                    .retrieve()
                    .body(InputStream.class);

            Objects.requireNonNull(body, "Wikipedia sent an empty response");

            try(var reader = new BufferedReader(new InputStreamReader(body, StandardCharsets.UTF_8))) {
                String line;
                while((line = reader.readLine()) != null) {
                    sink.send(Edit.from(jsonMapper.readTree(line)));
                }
            }

        }).start();
    }

}
```

Let's walk through it.

The constructor takes the `RestClient.Builder` that Spring Boot wires in. It sets the base URL and a `User-Agent` header. Wikimedia's [User-Agent policy](https://meta.wikimedia.org/wiki/User-Agent_policy) asks clients to identify themselves, so it's a good habit.

The `edits()` method is the interesting part. `SourceTask.fromProducer` takes a lambda that receives a `Sink`. Typing the parameter as `Sink<Edit>` tells Java what the `Source` will hold.

Inside the lambda:

- The request asks for `application/json`. With that `Accept` header, Wikimedia sends one edit per line instead of SSE. That's why a `BufferedReader` and `readLine()` are all we need.
- The body comes back as an `InputStream`, so we read it as it arrives instead of waiting for the whole response.
- `Objects.requireNonNull` fails fast if the body is empty.
- Each line becomes an `Edit` and goes into the sink with `sink.send(...)`.

Finally, `start()` submits the producer to run on its own thread and returns the `Source`. Notice that the HTTP request runs inside the lambda. The connection opens on the producer's thread, not the request thread.

Two more things happen for you. If the connection fails, `receiveNext()` in your loop throws. If you close the source early, Stream Source interrupts the lambda, and its `try` block closes the connection to Wikipedia.

## The Consumer: EditController

Now the browser side. The controller is an ordinary `@GetMapping` that writes SSE by hand from a blocking loop:

```java
@RestController
class EditController {

    private static final Logger log = LoggerFactory.getLogger(EditController.class);

    private final WikipediaClient wikipedia;
    private final JsonMapper json;

    EditController(WikipediaClient wikipedia, JsonMapper json) {
        this.wikipedia = wikipedia;
        this.json = json;
    }

    /**
     * Streams one wiki's edits to the browser as Server-Sent Events.
     *
     * <p>A plain blocking loop on the request thread. With virtual threads on,
     * that thread is cheap, so holding it open for minutes costs almost nothing.
     * When the browser leaves, the next write fails, the try block exits, and the
     * Source closes the connection to Wikipedia.
     */
    @GetMapping(path = "/edits", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    void edits(@RequestParam(defaultValue = "enwiki") String wiki, HttpServletResponse response) throws Exception {
        response.setContentType(MediaType.TEXT_EVENT_STREAM_VALUE);
        OutputStream out = response.getOutputStream();
        log.info("Streaming {} on {}", wiki, Thread.currentThread());

        try (Source<Edit> edits = wikipedia.edits()) {   // closing the Source hangs up on Wikipedia
            while (edits.receiveNext()) {          // blocks until Wikipedia sends the next change
                Edit edit = edits.next();
                if (edit.wiki().equals(wiki)) {
                    send(out, edit);               // throws when the browser has gone away
                }
            }
        }
    }

    private void send(OutputStream out, Edit edit) throws IOException {
        out.write(("data: " + json.writeValueAsString(edit) + "\n\n").getBytes(StandardCharsets.UTF_8));
        out.flush();
    }
}
```

The endpoint takes a `wiki` parameter that defaults to `enwiki`, the English Wikipedia. It sets the content type to `text/event-stream` and grabs the response's output stream. The log line prints the current thread, so you can see for yourself that the request runs on a virtual thread.

Then comes the loop. It asks the `Source` for the next edit, keeps the ones for the chosen wiki, and sends each one to the browser.

The `send` method writes one SSE message. That's the word `data:`, the edit as JSON, and a blank line. Then it flushes, so the browser sees the edit right away.

This loop holds the request thread for as long as the stream runs. That used to be a problem. With virtual threads, it isn't anymore.

Cleanup comes from try-with-resources. When the browser leaves, the next write fails. The `try` block exits, the `Source` closes, and the app hangs up on Wikipedia. The app only notices on the next write, so on a quiet wiki this can take a moment.

## What Happens at Runtime

Each stream uses two virtual threads.

- **The producer thread.** `SourceTask` starts it. It reads from Wikipedia and sends each edit into a queue.
- **The request thread.** This is your loop. It takes each edit out of the queue.

The queue holds up to 128 edits. If your loop is slow, the queue fills up and `sink.send` waits. That's backpressure, and you didn't write any code for it. If the queue is empty, `receiveNext()` waits. Both threads block, and on virtual threads that's cheap.

This is one producer and one consumer per stream. Every browser that hits `/edits` opens its own connection to Wikimedia and filters it by wiki. That's fine for a demo. If you wanted many browsers to share one upstream connection, you'd need a different design.

## Run the App

Start the app with the Maven wrapper:

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080`, pick a wiki, and press **Start**. The status reads **Connecting…** until the first edit arrives, then **Live**. Press **Stop** to end the stream.

You can also stream from the terminal:

```bash
curl -N "http://localhost:8080/edits?wiki=enwiki"
```

Each edit arrives as a Server-Sent Event:

```text
data: {"wiki":"enwiki","title":"Talk:2015 FIVB Volleyball Women's Club World Championship squads","user":"Eggcalledted","bot":false,"type":"edit","sizeChange":30,"url":"https://en.wikipedia.org/wiki/Talk:2015_FIVB_Volleyball_Women%27s_Club_World_Championship_squads"}
```

The `wiki` parameter takes any Wikimedia wiki id, such as `dewiki` or `wikidatawiki`.

A couple of things to know when you try it:

- Wikimedia closes every connection after 15 minutes. The browser reconnects on its own and shows **Reconnecting…** for a moment. `curl` just stops.
- The data is live and unfiltered. Titles come straight from Wikipedia, so anything can show up.

## When to Reach for Stream Source

Stream Source is a great fit for any live feed you'd read in a blocking app. Spring AI 3.0 and the MCP Java SDK plan to build on it, and Spring AI Agent already uses it. Beyond AI, think of SSE from another service, prices, scores, logs, or stock tickers. Anywhere you'd write a callback handler today, think about the loop instead.

<!-- Dan: once the Spring AI Agent post or video is live, link it here. -->

It's also worth being clear about when it isn't the right tool:

- **It's experimental.** It's 0.8.0, and the API can still change before 1.0. Try it, learn it, and give feedback. Think hard before you bet a production system on it today.
- **It needs virtual threads to make sense.** Without them, every open stream ties up a platform thread for its whole life. That's exactly the cost this approach avoids.
- **If you're already happy on WebFlux, you don't need to switch.** Reactive code still works and still scales. The adapters exist so the two worlds can talk.
- **It's about reading a stream.** If all you need is to send SSE from a Spring MVC controller, Spring already has `SseEmitter`.

If your app already runs on virtual threads, you don't need a reactive stack to stream data. Just block and use the loop.

Clone the [repo](https://github.com/danvega/stream-source-live-edits), run it, and switch between a busy wiki like `wikidatawiki` and a quiet one. Watch how the same loop handles both. Then try it in your own Spring and Java projects. The Spring team wants your feedback in the [stream-source issue tracker](https://github.com/spring-projects-experimental/stream-source/issues), so tell them what you like and what needs work.

Happy Coding
