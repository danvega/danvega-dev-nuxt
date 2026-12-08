---
title: "Build Your First AI Agent Team in Java with Spring AI Agent"
slug: spring-ai-agent-team-java
description: "Learn what Spring AI Agent adds to ChatClient by building a team that reviews talks: one typed reviewer, three at once, then a chair in plain Java."
author: "Dan Vega"
tags:
  - Spring AI
  - Java
  - AI
keywords:
  - spring ai agent
  - ai agents in java
  - spring ai agent tutorial
  - multi-agent spring ai
  - ChatClientAgent
  - GraphAgent
date: 2026-12-04T09:00:00.000Z
published: true
video: https://www.youtube.com/embed/mpobq_3ITaA
github: https://github.com/danvega/vegacon-program-committee
cover: spring-ai-agent-team-java.png
---

<!-- Dan: keywords are my best guess, not research. Run blog-seo-optimize once the prose is settled. -->

You can already build an agent with Spring AI. A `ChatClient`, a system prompt, and a few tools get you surprisingly far. So why would the Spring team ship a whole new project for agents?

Because one model call is only part of the story. The [Spring AI Agent announcement](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement) puts it in one line: an agent is a model plus a harness. `ChatClient` gives you the model. Spring AI Agent gives you the harness around it.

In this post I'll explain what Spring AI Agent adds to `ChatClient`. Then we'll build a small team of agents that reviews talks for a conference. We'll go from one typed reviewer, to three reviewers running at the same time, to a chair written in plain Java that makes the call.

::GitHubRepo{url="https://github.com/danvega/vegacon-program-committee"}
Follow along with the complete working example. Each step has its own branch.
::

## What Spring AI Agent Adds to ChatClient

Spring AI Agent is a new project from the Spring team. It brings type-safe agent building blocks to Java and Kotlin. It's built on Spring AI 2.1.

It's also incubating. Version 0.8.0 lives in the [spring-projects-experimental](https://github.com/spring-projects-experimental/spring-ai-agent) organization, and the API can still change. The plan is to merge it into Spring AI 3.0, which is set for May 2027.

Here's what it adds on top of the `ChatClient` you already know:

- **Typed agents.** An `Agent<I, O>` takes an input and returns an output. Usually those are records. You can wrap an existing `ChatClient` in one line.
- **Teams of agents.** A graph runs agents in order or at the same time. Plain code decides what runs next, not the model.
- **A person in the loop.** A run can pause for approval and resume later with the answer.
- **Durability.** A checkpoint after every step means a crashed run picks up where it stopped.

We'll use the first two in the main build, plus a step with no model at all. The last two show up in a bonus step at the end.

## The Example: A Program Committee for VegaCon

If you took my Spring Boot 4 crash course, you know [VegaCon](https://github.com/danvega/vegacon). It's a made-up conference for Java and Spring developers in Cleveland, Ohio. It has a schedule, speakers, and a call for papers (CFP).

<!-- Dan: link the Spring Boot 4 crash course post here once it's published (slug spring-boot-4-crash-course). It's still a draft, so I pointed at the VegaCon repo for now. -->

Every conference has the same problem with its CFP. Hundreds of talks come in, and each one needs a few reviewers. So let's build a program committee:

1. **Three reviewers** each read a talk and score it from 1 to 5. These are agents.
2. **A chair** averages the scores. A clear yes is accepted. A clear no is rejected. This is plain Java.
3. **A close call** goes to the organizer, a real person. That's the bonus step.

The review is blind. The `Talk` record has no speaker field, so the model never sees who submitted it:

```java
/**
 * A talk submitted to the VegaCon CFP. There's no speaker on purpose: the review is blind.
 */
public record Talk(String title, String description, String level, String format, Track track) {

    public String toPrompt() {
        return """
                Title: %s
                Description: %s
                Level: %s
                Format: %s
                Track: %s (%s)
                """.formatted(title, description, level, format, track, track.blurb());
    }

}
```

The `toPrompt()` method is a small helper. It turns a talk into the text the reviewers read, including a short blurb about the track. The talks themselves load from a `talks.json` file in the repo.

## Setting Up the Project

The project uses Java 25, Spring Boot 4.2.0, Spring AI 2.1.0, and Spring AI Agent 0.8.0.

Spring AI Agent isn't on [start.spring.io](https://start.spring.io) yet, so you add it to your `pom.xml` by hand:

```xml
<properties>
    <java.version>25</java.version>
    <spring-ai.version>2.1.0</spring-ai.version>
    <spring-ai-agent.version>0.8.0</spring-ai-agent.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-model-openai</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.experimental.ai</groupId>
        <artifactId>spring-ai-agent</artifactId>
        <version>${spring-ai-agent.version}</version>
    </dependency>
</dependencies>
```

The repo also imports the `spring-ai-bom` for Spring AI 2.1.0, and adds `spring-ai-agent-test` for the tests.

I'm using OpenAI's Responses API with `gpt-6.2-astra`. Because a `ChatClientAgent` wraps a `ChatClient`, you can swap in any model Spring AI supports. None of the agent code changes.

```yaml
spring:
  application:
    name: vegacon-program-committee
  main:
    banner-mode: off
  ai:
    openai:
      chat:
        api: responses
      responses:
        model: gpt-6.2-astra

logging:
  level:
    root: warn
```

You'll need an OpenAI API key in your environment:

```bash
export OPENAI_API_KEY=your-key-here
```

## Step 1: One Reviewer With a Typed Review

Check out the `step-1` branch to follow along.

An agent is just input in, typed output out. The output here is a record:

```java
public record Review(int score, String strength, String concern) {
}
```

Now the reviewer. This is the `ChatClient` you already know. You take the builder, set a system message, and build a client. The new part is the last line:

```java
@Configuration
public class Reviewers {

    @Bean
    Agent<String, Review> trackFitReviewer(ChatClient.Builder builder) {
        ChatClient client = builder.defaultSystem("""
                You review talks submitted to VegaCon, a conference for Java and Spring developers.
                Your one question: does this talk belong in the track it was submitted to?
                Score it from 1 (wrong track) to 5 (a perfect fit for the track).
                Name one strength and one concern, each in a single short sentence.
                """).build();
        return ChatClientAgent.of(client, Review.class);
    }

}
```

`ChatClientAgent.of(client, Review.class)` turns the client into an `Agent<String, Review>`. A string goes in. A `Review` comes out. There's no text to parse.

A `ChatClientAgent` is backed by the whole `ChatClient`, including its tool loop and advisors. Everything you've already built on `ChatClient` still works. If you want a refresher on that API, read [ChatClient vs ChatModel](/blog/chatclient-vs-chatmodel-spring-ai).

To run it, the app uses an `ApplicationRunner`. There's no REST endpoint. The runner fires once the application context is ready:

```java
@Bean
ApplicationRunner reviewFiveTalks(Talks talks, Agent<String, Review> trackFitReviewer) {
    return args -> {
        for (Talk talk : talks.all().subList(0, 5)) {
            Review review = trackFitReviewer.result(talk.toPrompt()).output();

            IO.println(review.score() + "/5  " + talk.title() + " [" + talk.track() + "]");
            IO.println("  + " + review.strength());
            IO.println("  - " + review.concern());
            IO.println();
        }
    };
}
```

`result()` runs the agent on the calling thread and waits for it. There's also `run()` if you want the agent on a thread of its own, with an event stream you can consume. Calling `output()` on the result gives you the typed `Review`.

Run it with `./mvnw spring-boot:run` and you'll see five talks, each with a score, a strength, and a concern.

Look closely at the scores, though. It gives almost every talk a 5. One reviewer, asking one question, isn't enough to decide anything. That's what step 2 fixes.

## Step 2: Three Reviewers at the Same Time

Check out the `step-2` branch.

Two more reviewers join the panel. Each one asks a different question: does the talk fit its track, will the audience get value from it, and would anyone pick it from the schedule?

They share the same role and differ only in their question:

```java
@Configuration
public class Reviewers {

    private static final String ROLE = """
            You review talks submitted to VegaCon, a conference for Java and Spring developers.
            Score the talk from 1 to 5.
            Name one strength and one concern, each in a single short sentence.
            """;

    @Bean
    Agent<String, Review> trackFitReviewer(ChatClient.Builder builder) {
        return reviewer(builder, """
                Your one question: does this talk belong in the track it was submitted to?
                1 means the wrong track. 5 means a perfect fit for the track.
                """);
    }

    @Bean
    Agent<String, Review> audienceReviewer(ChatClient.Builder builder) {
        return reviewer(builder, """
                Your one question: will Java and Spring developers get real value from this talk?
                Check that the level it claims matches what the description promises.
                1 means not worth their hour. 5 means they will talk about it all day.
                """);
    }

    @Bean
    Agent<String, Review> titleReviewer(ChatClient.Builder builder) {
        return reviewer(builder, """
                Your one question: would an attendee pick this session from the schedule?
                Judge only the title and description, as an attendee would see them.
                1 means they would skip it. 5 means a must-see.
                """);
    }

    private static Agent<String, Review> reviewer(ChatClient.Builder builder, String question) {
        ChatClient client = builder.defaultSystem(ROLE + question).build();
        return ChatClientAgent.of(client, Review.class);
    }

}
```

The three reviews come back together in a `Panel` record. It also knows how to average them:

```java
public record Panel(Review trackFit, Review audience, Review title) {

    public double averageScore() {
        return (trackFit.score() + audience.score() + title.score()) / 3.0;
    }

}
```

### Running Agents in Parallel

Now the team. This lives in a configuration class called `ProgramCommittee`. It builds one agent, the committee, out of the three reviewers:

```java
@Configuration
public class ProgramCommittee {

    @Bean
    Agent<Talk, Panel> committee(Agent<String, Review> trackFitReviewer, Agent<String, Review> audienceReviewer,
            Agent<String, Review> titleReviewer) {

        Node<String, List<Review>> panel = AgentNodes.parallel("panel",
                List.of(AgentNodes.subAgent("trackFit", trackFitReviewer),
                        AgentNodes.subAgent("audience", audienceReviewer),
                        AgentNodes.subAgent("title", titleReviewer)),
                SelectionPolicy.all());

        // An assembly line of steps that run in order: a Talk goes in, a Panel comes out
        Graph<Talk, Panel> graph = Graph.sequence()
            // What goes in at the start of the line
            .inputType(Talk.class)
            // Talk -> String: the text the reviewers read. Plain Java, no model call
            .transform(Talk::toPrompt)
            // String -> List<Review>: the parallel node, three reviewers read it at the same time
            .then(panel)
            // List<Review> -> Panel: reviews come back in the order the reviewers were declared
            .transform(reviews -> new Panel(reviews.get(0), reviews.get(1), reviews.get(2)))
            // What comes out at the end. Needed here because the line ends with a transform
            .outputType(Panel.class)
            // Turn the steps into a graph
            .build();

        // The whole line becomes one agent: give it a Talk, get a Panel
        return GraphAgent.builder(graph).build();
    }

}
```

There are two pieces here.

The first is the parallel node. `AgentNodes.parallel` takes a name and a list of subagents. You could list three, five, or a hundred. `SelectionPolicy.all()` waits until every branch succeeds. If one fails, that failure is thrown and the other branches are canceled.

The second is the graph. This part confused me at first, which is why the code has a comment on every line. Think of `Graph.sequence()` as an assembly line. A `Talk` goes in at the start. A `transform` step turns it into a string, with no model call. The parallel node turns that string into a list of reviews. Another `transform` packs the list into a `Panel`. Each step's output is the next step's input.

Finally, `GraphAgent.builder(graph).build()` turns the whole line into one agent. You give it a `Talk` and get a `Panel` back. To the code that calls it, a team of agents looks exactly like a single agent.

The runner now reviews one talk. You pick it with a `--talk` argument, and it defaults to the first one:

```java
@Bean
ApplicationRunner reviewOneTalk(Talks talks, Agent<Talk, Panel> committee) {
    return args -> {
        int index = args.containsOption("talk") ? Integer.parseInt(args.getOptionValues("talk").getFirst()) : 0;
        Talk talk = talks.get(index);

        long start = System.currentTimeMillis();
        Panel panel = committee.result(talk).output();
        long seconds = (System.currentTimeMillis() - start) / 1000;

        IO.println("Talk: " + talk.title() + " [" + talk.track() + "]");
        IO.println();
        print("Track fit", panel.trackFit());
        print("Audience", panel.audience());
        print("Title", panel.title());
        IO.println("Average: %.1f/5 (the panel took %ds)".formatted(panel.averageScore(), seconds));
    };
}
```

When I ran it on the first talk, "Testing Spring Boot 4 apps with Testcontainers", track fit gave it a 5. Audience and title each gave it a 4. The average was 4.3, and the whole panel took about four seconds. Your wording and scores will change from run to run.

Now we have three opinions instead of one. But nobody has decided anything yet.

## Step 3: A Chair in Plain Java

Check out the `step-3` branch.

Here's the idea I most want you to take away from this post. Not every step in an agent needs a model.

The chair's job is a rule. Average the three scores. 4.0 or more is accepted. 2.5 or less is rejected. Anything in between is a close call. You don't need a Large Language Model (LLM) for that. Plain Java is free, instant, and gives the same answer every time.

```java
public final class Chair {

    static final double ACCEPT_AT = 4.0;

    static final double REJECT_AT = 2.5;

    private Chair() {
    }

    public static Decision decide(Panel panel) {
        double average = panel.averageScore();
        Verdict verdict = average >= ACCEPT_AT ? Verdict.ACCEPTED
                : average <= REJECT_AT ? Verdict.REJECTED : Verdict.ORGANIZER_DECIDES;
        return new Decision(verdict, panel);
    }

}
```

The `Decision` carries the verdict and the panel that led to it:

```java
public record Decision(Verdict verdict, Panel panel) {
}
```

```java
public enum Verdict {

    ACCEPTED, REJECTED, ORGANIZER_DECIDES

}
```

To put the chair in the graph, you make it a node. `AgentNodes.builder` creates a node from any Java function. You give it a name, an input type, an output type, and an action:

```java
Node<Panel, Decision> chair = AgentNodes.builder("chair")
    .inputType(Panel.class)
    .outputType(Decision.class)
    .action(Chair::decide)
    .build();
```

Then the assembly line gets one more step at the end. The committee is now an `Agent<Talk, Decision>`:

```java
// An assembly line of steps that run in order: a Talk goes in, a Decision comes out
Graph<Talk, Decision> graph = Graph.sequence()
    // What goes in at the start of the line
    .inputType(Talk.class)
    // Talk -> String: the text the reviewers read. Plain Java, no model call
    .transform(Talk::toPrompt)
    // String -> List<Review>: the parallel node, three reviewers read it at the same time
    .then(panel)
    // List<Review> -> Panel: reviews come back in the order the reviewers were declared
    .transform(reviews -> new Panel(reviews.get(0), reviews.get(1), reviews.get(2)))
    // Panel -> Decision: the chair decides
    .then(chair)
    // Turn the steps into a graph
    .build();

// The whole line becomes one agent: give it a Talk, get a Decision
return GraphAgent.builder(graph).build();
```

Run it again on the first talk. When I did, the average came out to 4.3, so the chair accepted it. No person needed.

Because the chair is plain Java, it's also easy to test. The repo's `ChairTests` class checks four panels, like scores of 5, 3 and 3 going to the organizer, with no model involved.

That's the pattern in one line: use AI for judgment, and code for rules.

## Bonus Step 4: Ask the Organizer

I didn't cover this step in the video, but it's on the `step-4` branch and on `main`. It uses the other two building blocks: a person in the loop and durability.

In step 3, a close call prints `ORGANIZER_DECIDES`, but nobody actually gets asked. Step 4 fixes that. The run pauses and waits for the organizer. It keeps waiting even if the app stops and starts again.

This needs one more dependency:

```xml
<dependency>
    <groupId>org.springframework.experimental.ai</groupId>
    <artifactId>spring-ai-agent-checkpoint</artifactId>
    <version>${spring-ai-agent.version}</version>
</dependency>
```

A straight assembly line can't branch, so the committee switches from `Graph.sequence()` to `Graph.builder()`. That lets you add edges yourself:

```java
@Configuration
public class ProgramCommittee {

    @Bean
    CheckpointStore checkpointStore() {
        return new FileCheckpointStore(new File("checkpoints"));
    }

    @Bean
    Agent<Talk, Verdict> committee(Agent<String, Review> trackFitReviewer, Agent<String, Review> audienceReviewer,
            Agent<String, Review> titleReviewer, CheckpointStore checkpointStore) {

        Node<String, List<Review>> panel = AgentNodes.parallel("panel",
                List.of(AgentNodes.subAgent("trackFit", trackFitReviewer),
                        AgentNodes.subAgent("audience", audienceReviewer),
                        AgentNodes.subAgent("title", titleReviewer)),
                SelectionPolicy.all());

        Node<Panel, Decision> chair = AgentNodes.builder("chair")
            .inputType(Panel.class)
            .outputType(Decision.class)
            .action(Chair::decide)
            .build();

        Node<Decision, Verdict> organizer = AgentNodes.interrupt("organizer", Decision.class, Verdict.class,
                decision -> decision);

        // Edges are tried in the order they are added.
        Graph<Talk, Verdict> graph = Graph.builder().inputType(Talk.class).outputType(Verdict.class).build(g -> g
            .transformingEdge(g.start, panel, Talk::toPrompt)
            .transformingEdge(panel, chair, reviews -> new Panel(reviews.get(0), reviews.get(1), reviews.get(2)))
            .conditionalEdge(chair, organizer, decision -> decision.verdict() == Verdict.ORGANIZER_DECIDES)
            .transformingEdge(chair, g.end, Decision::verdict)
            .edge(organizer, g.end));

        return GraphAgent.builder(graph).enable(new CheckpointFeature(checkpointStore)).build();
    }

}
```

Three things are new:

- `AgentNodes.interrupt` creates the `organizer` node. When the run reaches it, the run pauses and hands the `Decision` to whoever is waiting.
- The `conditionalEdge` only leads to the organizer on a close call. Edges are tried in order, so every other decision takes the next edge straight to the end.
- `CheckpointFeature` saves the run after each step, in a `checkpoints` folder.

In `Application`, a paused run shows up as an `InteractionRequiredException`. The app prints the reviews and stops. When you run it again with `--accept` or `--reject`, it calls `resumeResult` with your answer:

```java
// The talk number names the run, so a later run of the app can come back to it
RunIdentification run = new RunIdentification("vegacon", "talk-" + index);

if (args.containsOption("accept") || args.containsOption("reject")) {
    Verdict answer = args.containsOption("accept") ? Verdict.ACCEPTED : Verdict.REJECTED;
    IO.println("Organizer: " + committee.resumeResult(run, answer).output());
    return;
}

try {
    IO.println("Chair: " + committee.result(talk, run).output());
}
catch (InteractionRequiredException closeCall) {
    Decision decision = (Decision) closeCall.getPayload();
    IO.println();
    print("Track fit", decision.panel().trackFit());
    print("Audience", decision.panel().audience());
    print("Title", decision.panel().title());
    IO.println("Average: %.1f/5. That's a close call, so the organizer decides.".formatted(decision.panel().averageScore()));
    IO.println("Paused. To decide, run again with --talk=%d --accept or --talk=%d --reject".formatted(index, index));
}
```

Talk 55 in the sample data is vague on purpose, so it lands in the middle:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--talk=55"
```

```text
Talk: Some lessons from Spring [SPRING]

Track fit: 4/5
  + Potential to deliver real-world advanced Spring lessons and practical production experience.
  - The abstract is vague and lacks concrete takeaways or a clear outline, making it hard to assess technical depth.
...
Average: 3.0/5. That's a close call, so the organizer decides.
Paused. To decide, run again with --talk=55 --accept or --talk=55 --reject
```

The app has stopped. Start it again with your answer:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--talk=55 --accept"
```

```text
Talk: Some lessons from Spring [SPRING]
Organizer: ACCEPTED
```

The run picks up where it paused. The reviewers aren't asked again, so there are no new model calls.

## Testing Agents Without a Model

You don't need an API key to run the tests. Spring AI Agent ships a `spring-ai-agent-test` module with a `ScriptedChatModel`. It replies with whatever you script, so the tests are fast and free.

My favorite test in the repo proves the three reviewers really run at the same time. Each scripted reply waits until all three reviewers have asked. If they ran one at a time, the first reply would give up after five seconds and the test would fail:

```java
@Test
void theThreeReviewersReadTheTalkAtTheSameTime() {
    // Each reply waits until all three reviewers have asked. Run one at a time, this would time out.
    CountDownLatch allAsking = new CountDownLatch(3);
    ScriptedChatModel model = new ScriptedChatModel()
        .replyWhen("does this talk belong in the track", waitFor(allAsking, review(5)))
        .replyWhen("get real value from this talk", waitFor(allAsking, review(5)))
        .replyWhen("pick this session from the schedule", waitFor(allAsking, review(4)));

    Verdict verdict = committee(model, new InMemoryCheckpointStore()).result(talk).output();

    assertThat(verdict).isEqualTo(Verdict.ACCEPTED);
    assertThat(model.getPrompts()).hasSize(3);
}
```

Run them with `./mvnw test`. Another test in the same class pauses a run, builds a brand new committee like after a restart, and answers it.

## When You Don't Need Spring AI Agent

If one `ChatClient` call answers your question, keep using `ChatClient`. A graph adds types, nodes, and edges. That's worth it when your work has steps, needs more than one opinion, or needs a person to sign off. It's overhead when it doesn't.

Also remember this is version 0.8.0 of an incubating project. The API can change before it joins Spring AI 3.0. I'd happily build demos and internal tools with it today. Pin the version and expect to update your code.

And when you do put agents into a real system, start small. I like to treat an agent like an intern. I don't give it the hardest problem first, and I don't give it access to everything. For support tickets, I'd start by letting it sort tickets into the right categories, with read access only. If it does a good job, then maybe it gets to work on low-priority items. Our program committee works the same way. The agents give their opinions, but plain Java and a person make the final call.

## What Will You Build?

The same shape works for a lot of problems:

- **Incident triage.** An alert fires. Agents check the logs, the metrics, and recent deploys at the same time. A person approves the fix.
- **Research reports.** An agent researches with tools, another checks for compliance, and a person approves the result.
- **Support tickets.** Sort the ticket, draft a reply, and ask a person before it goes out.
- **Review panels.** Several reviewers with different questions, like this demo. Code makes the call.

I'm already thinking about my own. I get comments on YouTube, LinkedIn, and everywhere else. I'd like a team of agents to triage them and tell me which ones need my attention first.

Clone the repo and start at `step-1`. Then open talk 55 on `main` and decide it yourself. If you want to hear more about the project from the person who announced it, Sébastien Deleuze joined Spring Office Hours to talk about it in [episode S5E32](https://spring.io/blog/2026/12/07/spring-office-hours-podcast-S5E32).

Happy Coding
