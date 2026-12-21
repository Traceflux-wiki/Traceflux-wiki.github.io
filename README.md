# Introducing Traceflux: Streaming AI agent telemetry with Apache Kafka

*An open-source, OpenTelemetry-native library that connects agent activity across frameworks and makes it available to streaming applications.*

As AI applications evolve from individual assistants to multi-agent workflows, understanding what happened during an execution becomes more difficult. A single task may involve several agents, tool calls, model interactions, and handoffs. Each component can produce useful traces, yet those traces may be stored in different systems or represented in different formats.

Imagine a customer-service workflow in which one agent interprets a request, another retrieves account information, and a third executes an action. If the workflow stalls, developers need to see more than the last failing call. They need to connect the activity across agents and follow the conversation as it moves through the system.

Existing tracing tools help inspect agent behavior. But teams also need a way to bring telemetry together and make it continuously available to the monitoring, analytics, and event-processing applications they already use. That is the gap Traceflux is designed to address.

## Introducing Traceflux

Traceflux is an open-source, OpenTelemetry-native library for capturing, correlating, normalizing, and streaming AI agent telemetry to Apache Kafka. It works with existing instrumentation, giving developers a path to make agent activity available as a stream without rewriting their applications.

Traceflux does not replace an observability platform or attempt to diagnose every failure itself. It provides a telemetry capture and delivery layer. Downstream consumers can use the resulting records to calculate metrics, investigate workflow behavior, or power their own monitoring and control applications.

## How it works

Agent applications emit spans and related signals through supported instrumentation. Traceflux collects those signals, retains their original attributes, adds normalized observation data and correlation context, and exports records to a chosen destination. With Kafka, the events become available to independent consumers as they arrive.

![Traceflux telemetry pipeline: existing agent instrumentation feeds Traceflux, which streams records to Kafka for downstream consumers.](images/traceflux-pipeline.png)

*Traceflux telemetry pipeline: existing agent instrumentation feeds Traceflux, which streams records to Kafka for downstream consumers.*

## What developers can do with Traceflux

**Reuse existing instrumentation.** For Langfuse applications, Traceflux offers a drop-in export path. Developers can retain existing `@observe` decorators and enable Kafka export before initializing the Langfuse client. Applications built directly with OpenTelemetry can use Traceflux without depending on Langfuse.

**Bring different tracing ecosystems together.** Traceflux supports Langfuse, OpenInference-based instrumentation used with Arize and Phoenix, and OpenTelemetry GenAI conventions. It maps telemetry to a common observation structure while retaining the source attributes, making cross-framework consumption more practical.

**Follow multi-agent conversations.** Traceflux exposes session and user identifiers in Kafka records and supports conversation correlation for Google A2A interactions using W3C trace context and OpenTelemetry baggage, with message metadata as a fallback. It also handles Google ADK coordinator and host-agent spans.

**Stream to the destination that fits.** Kafka is the main streaming path. Console and file outputs support local experimentation, and OTLP can integrate with OpenTelemetry Collector pipelines. Kafka records support JSON or Avro, including Confluent Schema Registry; partitioning can use trace identifiers or a custom key for conversation-level grouping.

## A small change to get started

For an application already instrumented with Langfuse, the core configuration is just two lines, placed before Langfuse client initialization:

```python
import traceflux.langfuse_dropin as tfd
tfd.enable(transport="kafka")
```

The existing Langfuse `@observe` instrumentation remains in place. Teams can choose Kafka-only export or retain Langfuse alongside Kafka for migration and shadow testing. For new applications, Traceflux also supports direct OpenTelemetry integration.

Developers should review the export-mode guidance before deploying sensitive workloads. In dual-export mode, the additional Kafka processor does not receive Langfuse SDK export-time media externalization and masking. The user guide describes the configuration and operational considerations in more detail.

## Why a streaming approach matters

A continuous telemetry stream creates options beyond inspecting individual traces. A stream processor could compute tool-call latency or retry rates; a monitoring application could correlate activity across agents; an investigation workflow could reconstruct the sequence of events associated with a conversation. These are examples of what downstream consumers can build, not automatic diagnosis or remediation performed by Traceflux.

Separating telemetry delivery from downstream interpretation also lets teams connect agent signals to existing data infrastructure and choose the analytics or response logic appropriate to their applications.

## Built for experimentation and extension

The initial Traceflux 0.1.0 release includes examples for Langfuse, Arize/OpenInference, OpenTelemetry GenAI, multi-agent sessions, and Google A2A. The project reports 227 broker-free unit tests, alongside optional SDK integration tests. Developers can first inspect output through the console transport, then try Kafka locally and connect their own consumers.

Traceflux is an early release, and feedback from developers operating multi-agent systems will help shape its next steps. We welcome issues, contributions, and new integration use cases.

## Get involved

- Explore the open-source repository: <https://github.com/IBM-Labs/traceflux>
- Read the user guide: <https://github.com/IBM-Labs/traceflux/blob/main/USERGUIDE.md>
- Read about related runtime diagnosis and recovery work: <https://www.linkedin.com/pulse/when-ai-agents-get-stuck-building-multi-agent-systems-sindhgatta-3tlke/>
- Explore the related research paper: <https://arxiv.org/abs/2609.34701>
