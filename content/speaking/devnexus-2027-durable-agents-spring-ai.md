---
slug: devnexus-2027-durable-agents-spring-ai
title: "Durable, composable and scalable agents with Spring AI 3.0"
published: true
date: "2027-03-29"
conference: DevNexus 2027
conferenceUrl: https://devnexus.com/
location: Atlanta, GA
description: "A look at the new spring-ai-agent module in Spring AI 3.0 and how it helps you build agents that are composable, durable, observable and ready for production."
---

Presented with Soby Chacko.

Getting an LLM to call a few tools is the easy part. Running agents in production is harder: a multi-step agent will crash partway through, stop to wait for a human, hand work to other agents and stream tokens to thousands of users at once. Spring AI 3.0 adds a new spring-ai-agent module for these problems, built with the same type safety, extensibility and operational focus as the rest of the Spring portfolio.

This talk covers its key features:

- **Composable:** an agent is a typed generic Agent transformation. You can build one from a ChatClient you already have, or from a graph whose nodes call the model and run tools. Graph agents can orchestrate nested agents. Their conversations can be shared, forked or isolated. Mismatched contexts are caught when the agent is built, not halfway through a run.
- **Durable:** the durability feature snapshots each completed step, so a run that crashed picks up where it stopped instead of calling the LLM again. The same mechanism powers human-in-the-loop: interrupt nodes pause a run and resume it with the human's answer, even deep inside nested agents. For production-grade orchestration, nodes can also run as Temporal activities.
- **Observable and extensible:** logging, conversation persistence and compaction, and durability are all pluggable features. Each one is written once on a single set of hooks and sees every model call, tool call and node, including those of nested agents.
- **Scalable:** Spring AI 3.0 provides a unified API with either a blocking call or an imperative event stream with backpressure, designed for virtual threads and structured concurrency, with no reactive programming required.

You'll leave knowing how to design agentic systems that are reliable, testable and ready for production, and how the new module fits into the Spring AI programming model.
