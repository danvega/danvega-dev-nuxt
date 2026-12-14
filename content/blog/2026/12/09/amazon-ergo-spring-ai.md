---
title: "How to Use Amazon Ergo in Spring AI with Amazon Bedrock"
slug: amazon-ergo-spring-ai
description: "Call Amazon Ergo from a Spring AI app on Amazon Bedrock. Set up aws login, configure Bedrock Converse, and build blocking and streaming chat endpoints."
author: "Dan Vega"
tags:
  - Spring AI
  - AWS
  - Java
keywords:
  - amazon ergo
  - amazon ergo spring ai
  - spring ai bedrock converse
  - amazon bedrock java
  - spring ai aws login
  - ergo open weights model
date: 2026-12-09T09:00:00.000Z
published: true
cover: amazon-ergo-spring-ai.png
video: https://www.youtube.com/embed/S3zLNSg8vb0
github: https://github.com/danvega/spring-ai-ergo
---

<!-- Dan: keywords are my best guess, not research. Run blog-seo-optimize once the prose is settled. -->
<!-- Dan: the cover is ~/Downloads/amazon-ergo-spring-ai-round-1-variation-1-1920x1080.jpg. Publishwell has the Thumbnail step as skipped, so check this is the thumbnail that's live on YouTube. -->

Amazon just released its own large language model, and it's an open weights model. That's a big deal. Amazon Ergo is built for software engineering and agentic workflows, and it's fast and cheap to run on Amazon Bedrock.

Better yet, if you write Java, you don't need to wait for anything new to use it. Spring AI already supports Amazon Bedrock. Point it at Ergo and your code works.

In this post I'll cover what Ergo is and why it caught my eye. Then we'll build a small Spring AI app that talks to Ergo through Bedrock. We'll get AWS authentication working, fix the one dependency I forgot, and stream responses back.

::GitHubRepo{url="https://github.com/danvega/spring-ai-ergo"}
Follow along with the complete working example.
::

## What Is Amazon Ergo?

Ergo is Amazon's new model, released on December 1, 2026. Amazon calls it an agentic reasoning model built for real-world work. You can read the details in [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) and on the [Ergo product page](https://aws.amazon.com/products/ergo/).

Three things stood out to me.

**It's open weights.** You can call it as a service on Bedrock. You can also download the weights and run it on your own hardware, or fine-tune it with your own data. There are a lot of great open weights models out there. This one has the potential to be one of the best.

**It's built for speed and cost.** Amazon says Ergo runs at over 400 output tokens per second on Bedrock, where it's served on AWS Trainium3. That's more than twice as fast as comparable models. It costs $1 per million input tokens and $3 per million output tokens.

**Your data stays yours.** On Bedrock, Ergo runs with zero data retention. Amazon doesn't store your prompts or outputs, and your data is never used to train models.

Like every model release, Ergo comes with benchmarks. I know we all have benchmark fatigue. They aren't the only thing to go by, but they're a good first sign, and Ergo's numbers are in a really good spot. Treat them as Amazon's claims until you've tried the model on your own work.

## Check Your AWS Access First

Before you write any code, make sure your AWS account can actually call Ergo.

There are two ways to sign in to AWS right now. There's the classic login with an Identity and Access Management (IAM) user. There's also a newer sign-up flow where you can use something like a Gmail address. I tried the new way first. I got logged in, but I couldn't use Ergo from there. When I switched back to my classic login, it worked.

The quick test is to open Amazon Bedrock in the AWS Console, pick Ergo in the model picker, and send a prompt like "What is Amazon Ergo?" If you get an answer, you're good. If you get a 403 that says the model isn't available for your account, try another account or ask AWS Support to turn it on.

## Create the Spring AI Project

Head over to [start.spring.io](https://start.spring.io) and create a new project with these settings:

- Java and Maven
- Spring Boot 4.2.0, which brings in Spring AI 2.1
- YAML for configuration
- Java 17 or later (Spring Boot 4 still baselines on Java 17)

<!-- Dan: in the video you picked JDK 27, but the repo pins Java 25 (.sdkmanrc and pom). I wrote "17 or later" here, and the pom snippet further down shows 25. Change it if you want to name one version. -->

For dependencies, add **Spring Web** and **Amazon Bedrock Converse**.

When you search for Amazon you'll see two Bedrock entries. Amazon Bedrock Converse is the one you want for chat. It gives you one interface for chat models on Bedrock, with tool calling, multimodal inputs, and streaming. The plain Amazon Bedrock starter is for embedding models, which you only need for things like loading documents into a vector store.

This is one of the things I'll keep repeating about Spring AI: you write code to an abstraction. We're picking Ergo today. If you want to swap it for a different model later, none of your code changes.

Generate the project, unzip it, and open it in your editor of choice.

## Sign In with aws login

There's more than one way to give Spring AI your AWS credentials. The [Spring AI Bedrock docs](https://docs.spring.io/spring-ai/reference/api/bedrock.html) list them all. For this demo, I use the `aws login` command, which means there are no API keys in the app at all.

You'll need the AWS Command Line Interface (CLI) v2, in a version that has `aws login`. Run it:

```bash
aws login
```

It opens your browser. Sign in and pick the account you want. If the CLI asks for a Region, enter `us-east-2`. You can pick a different one, just change the configuration to match.

To check that it worked, run this. You should see your account number:

```bash
aws sts get-caller-identity
```

`aws login` saves a session to your default profile. That's where Spring AI will find it.

## Configure Bedrock and Ergo

If you start the app now, it won't work yet. Open `src/main/resources/application.yaml` and set the Region and the model:

```yaml
spring:
  application:
    name: spring-ai-ergo
  ai:
    bedrock:
      aws:
        # Credentials come from `aws login`
        region: us-east-2
      converse:
        chat:
          # Ergo 1.0 is only served through an inference profile.
          # Use global.amazon.ergo-1.0 to route outside the US.
          model: us.amazon.ergo-1.0
```

Two things to notice here.

The Region matters because Spring AI defaults to `us-east-1`. If you signed in with `us-east-2`, you need to say so.

The model ID needs the `us.` prefix. I tried plain `amazon.ergo-1.0` first, and it doesn't work for calls. Ergo is only served through an inference profile: `us.amazon.ergo-1.0` in the US, or `global.amazon.ergo-1.0` to route outside it. You can see the settings for the model in the Bedrock console's model picker.

## Build the Chat Endpoint

Now for the code. Create a `ChatController`:

```java
package dev.danvega.ergo;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

@RestController
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/chat")
    public String chat(@RequestParam(defaultValue = "Tell me a fun fact about Java") String message) {
        return chatClient.prompt()
                .user(message)
                .call()
                .content();
    }
}
```

If you're new to Spring AI, `ChatClient` is the top-level abstraction you write code to. It's an interface. You can create one with its static factory methods, or with a builder.

`ChatClient.Builder` is also an interface. Spring Boot puts a `DefaultChatClientBuilder` in the application context, already wired to the model you configured. Ask for a builder in your constructor and Spring hands you that instance. You call `build()` and you have a `ChatClient`.

The endpoint itself is one call. Send a prompt with the user's message, make a blocking call, and return the content.

In the video I returned a `ChatResponse` instead, using `.chatResponse()` in place of `.content()`. That shows you all the metadata that comes back, like the ID and rate limit details. Oddly, the model name in that metadata came back empty, even though Ergo answered the request.

<!-- Dan: the code above is from the repo, which returns content(). The ChatResponse version from the video is only described in prose. Add a snippet if you want it shown. -->

## Fix the Credential Error

Start the app and send a request:

```bash
curl "http://localhost:8080/chat?message=Tell%20me%20a%20fun%20fact%20about%20Java"
```

When I did this in the video, I got a 500 error. The log said it was unable to load credentials from any of the providers.

Here's the one thing I forgot. The AWS SDK can only read an `aws login` session when its `signin` module is on the classpath. Add it to your `pom.xml`:

```xml
<!-- Lets the AWS SDK read credentials from `aws login` (login_session) -->
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>signin</artifactId>
    <version>${aws-sdk.version}</version>
</dependency>
```

Pin it to the same AWS SDK version that Spring AI pulls in:

```xml
<properties>
    <java.version>25</java.version>
    <spring-ai.version>2.1.0</spring-ai.version>
    <!-- Match the AWS SDK version that Spring AI pulls in -->
    <aws-sdk.version>2.55.14</aws-sdk.version>
</properties>
```

This comes from the AWS SDK, not Spring AI, and the Spring AI docs don't cover `aws login` yet. That's why it's easy to miss.

Restart the app and try again. Now you get an answer back from Ergo:

```text
The Java programming language was originally named Oak, after a tree outside creator James Gosling's office...
```

### How Spring AI finds your credentials

You never put a key in this app, so how does it find one? Spring AI checks these places in order and uses the first one it finds:

1. The `spring.ai.bedrock.aws.access-key` and `secret-key` properties
2. The `spring.ai.bedrock.aws.profile.name` property
3. Java system properties
4. Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`)
5. The default profile in `~/.aws`
6. Container, EC2 instance, or web identity credentials when the app runs on AWS

We set none of the properties, so the app lands on step 5: the session `aws login` saved. Reading that session is the job of the `signin` module.

## Stream the Response

A blocking call is fine for a short answer. For anything longer, you want to stream the response back as the model writes it. Add a second endpoint to the same controller:

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam(defaultValue = "Tell me a fun fact about Java") String message) {
    return chatClient.prompt()
            .user(message)
            .stream()
            .content();
}
```

It looks almost the same as the first one. Instead of `call()`, which blocks, you call `stream()`. That returns a `Flux<String>`, and the endpoint produces a text event stream.

Use `-N` with curl so it prints the response as it arrives:

```bash
curl -N "http://localhost:8080/stream?message=Count%20from%201%20to%205"
```

```text
data: 1, 2,

data:  3, 4, 5
```

Streaming shines with a bigger prompt. In the video I asked for ten cities in Florida I must visit and why. Miami, Orlando, Key West, St. Augustine, and Tampa came streaming back one piece at a time. Great places, by the way.

If you want to go further with streaming, I built a full [streaming chat bot with Spring AI](/blog/spring-ai-streaming-chatbot) a while back.

## Things to Watch For

Ergo is brand new, so a few things can trip you up.

- **Thinking tokens count against `max-tokens`.** Ergo thinks before it answers. If you set a small limit, like 100, it can spend all of them thinking and return no text. The demo leaves the limit unset.
- **Sessions expire.** If you see "The refresh token has expired", run `aws login` again and restart the app.
- **Old access keys win.** If `~/.aws/credentials` has keys under `[default]`, the SDK uses them instead of your `aws login` session. Remove them, or you may get "The security token included in the request is invalid".
- **Named profiles need one more line.** If you signed in with `aws login --profile my-aws`, set `spring.ai.bedrock.aws.profile.name` to `my-aws`.
- **A 503 isn't your code.** "Bedrock is unable to process your request" means Bedrock is busy. Capacity was tight in Ergo's first week, so wait and try again.
- **Don't use root.** For anything beyond a quick test, use an IAM user or an IAM Identity Center user.

## Swap Models Without Changing Code

This is my first run at putting Ergo into a Spring AI application. It's fast, it's cost-effective, and it's aimed at the kind of apps I like building these days.

The part I like most has nothing to do with Ergo, though. Most of my Spring AI apps use more than one model. Maybe one for images, one for code, and one for text. When I want to try Ergo in one of those spots, I change the model in my configuration. The `ChatClient` code stays exactly the same. If you want to see that pattern in more depth, I wrote about [calling multiple LLMs with Spring AI](/blog/spring-ai-multiple-llms), and about [ChatClient vs ChatModel](/blog/chatclient-vs-chatmodel-spring-ai) if you're not sure which API to start with.

So clone the repo, run `aws login`, and point it at a prompt from your own work. That will tell you more about Ergo than any benchmark chart.

Happy Coding
