---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**November 14, 2026, from 09:00**  
AWS Event Hall, 26th floor of Bitexco Tower, Ho Chi Minh City

## From an ML workflow to an IT assistant

The session opened with networking and an AWS AI/ML overview. The SageMaker segment followed the lifecycle of a model from data preparation and training to deployment and monitoring. The workshop then shifted to foundation models and a live AgentCore demo. It used an internal IT assistant to explain how a promising prototype can be made ready for everyday use.

The demo scenario was an employee asking how to request VPN access. The assistant searched internal guidance, combined the relevant steps and cited the result. A useful test set gives it both questions covered by the guides and questions that require clarification or referral to IT. This checks whether answers stay grounded when internal guidance changes or is incomplete.

## Tools, memory and access

Using Strands Agents, a developer could expose documentation search as a read-only tool and describe when it is useful. AgentCore Memory can retain that the conversation concerns VPN access when the next message simply asks where to submit it. The answer's supporting facts still come from the retrieved guide. [Strands Agents SDK](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/) · [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

Before rollout, define who can call the assistant and what resources the assistant itself can reach. AgentCore Identity addresses those access rules. Bedrock Guardrails can enforce the content policy, with test cases for requests that should pass and those that should be blocked. [AgentCore authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)

## What to measure during a trial

A trace in CloudWatch can locate time spent on retrieval, model calls or external tools. Configure timeouts and bounded retries for dependencies. When a tool remains unavailable, let the assistant report which part it completed and what it could verify. [AgentCore observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) · [Handling tool failures](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)

Compare model and prompt variants on the same questions. Track supported answers, response time and cost for each successful task, then adjust model choice, token budgets and tool-call limits. The same approach can be reused for a Bedrock assistant that searches internal project documentation, with shared prompt templates and guardrail tests. [Cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html)

## Event gallery

![Slide on authorization for AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Attendees in the Cloud Mastery hall](/images/4-Event/Event-3/3.2.jpg)

![Cloud Mastery presentation in progress](/images/4-Event/Event-3/3.3.jpg)

![Event group photo at the AWS venue](/images/4-Event/Event-3/3.4.jpg)
