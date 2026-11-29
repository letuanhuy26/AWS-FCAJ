---
title: "Building Agentic AI — Context Optimization with Amazon Bedrock"
draft: true
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---

**Scheduled for December 5, 2026, from 09:00**  
26th floor of Bitexco Financial Tower, Ho Chi Minh City

## Planned agenda

Nguyen Gia Hung is listed for the AWS opening on agentic workflows, followed by AWS Solutions Architect Kien Nguyen on AgentCore architecture. The partner sessions feature Diaflow founder Viet Pham, CloudThinker co-founder Thang Ton and CloudThinker engineering lead Henry Bui. AWS Community Leader Kha Van is listed for the practical exercise.

## Building blocks on AWS

The AWS segment traces the move from chat interfaces to tool-using agents and then to systems with several coordinated roles. The outline names CrewAI, Google ADK, LangGraph, LangChain, LlamaIndex, OpenAI Agents SDK and Strands Agents as framework options.

| AgentCore area | Role in the workflow |
| --- | --- |
| Memory and tools | Carry context across turns and retain longer-term information, with self-managed storage as an option. Gateway connects approved APIs and Lambda functions through MCP and IAM. The browser and interpreter support authorized web and analysis tasks. |
| Runtime and identity | Run agents in isolated sessions, including longer jobs. Assign workload identities and scope calls to approved tools and APIs for auditing and access control. |
| Observability | Trace agent decisions and tool calls. Use logs, token counts and latency measurements to follow behavior and cost. |

Managed components handle infrastructure to support scaling and governance. The outline also lists solutions from AWS Marketplace and a proof-of-concept demo. [AgentCore demo](http://agentcore.builderstudio.marketing.aws.dev)

## Partner workflows and context

Diaflow presents workflow automation that can run inside enterprise infrastructure to keep business data within its required boundary. Its multi-agent workflow builder can package results as widgets or integrate into other systems. Examples include extraction and analysis, procurement, clinical processes, digitizing measurements from legacy systems and online payments.

CloudThinker focuses on operations across cloud providers, including code review, observability, incident response and automation. Kubernetes management and Cloud Keeper are listed as upcoming. The architecture starts with a small ReAct flow and adds evaluation and telemetry early. Larger tasks may call for separate sessions or specialist agents with a supervisor and explicit handoffs. The planned lab covers prompt caching, shortening accumulated context, combining overlapping tools and calling independent tools in parallel.

## What to evaluate afterward

For a project prototype, start with a narrow task and a small tool set. Add memory and telemetry where interactions need to be measured. Compare completion accuracy, required context, time and cost. Diaflow provides an example for private business workflows, while CloudThinker focuses on cloud operations and infrastructure.
