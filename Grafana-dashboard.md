# Beyond Telemetry Streaming: Extending Traceflux with Kafka

*Building on Traceflux’s telemetry pipeline to power monitoring, workflow analytics and downstream applications.*

## The next step begins where the stream ends

In the announcement post, we introduced Traceflux as an open-source, OpenTelemetry-native library for capturing, correlating, normalizing and streaming AI agent telemetry to Apache Kafka. The goal was straightforward: make activity across agents, tools and model interactions available as a continuous stream, without asking teams to rebuild their existing instrumentation.

That establishes the telemetry pipeline. The next question is what teams can do with the data once it reaches Kafka.

Kafka creates a useful separation between the applications producing telemetry and the systems that consume it. Agent applications can continue to emit spans through their existing instrumentation, Traceflux can take care of making those signals available as events, and independent consumers can use the stream for different operational and analytical needs.

## One customer request. Many moving parts.

Consider the customer-service workflow from the announcement post. One agent interprets a customer request, another retrieves account information, and a third performs an action. A coordinator connects these steps and returns a response.

From the application's point of view, this may look like one request. In practice, it can involve several agent executions, model calls, tool invocations and hand-offs. If the workflow stalls or returns an unexpected result, teams need to understand how those individual operations fit together.

Traceflux addresses the telemetry side of this problem. It captures the signals produced by supported instrumentation, preserves source attributes and trace relationships, adds normalized observation data and correlation context, and exports records to Kafka. With the telemetry available as a stream, teams can go beyond inspecting individual traces and build consumers that answer broader questions.

For example: How long does account retrieval usually take? Which tool is responsible for repeated failures? Are retries concentrated in one agent? Does a change to a prompt or model affect the overall workflow?

## One telemetry pipeline. Many ways to put it to work.

The architecture introduced in the announcement post remains the foundation. Agent applications produce telemetry through existing instrumentation; Traceflux captures and prepares that telemetry; Kafka makes the resulting records available to downstream applications.

The extension is at the consumer side. Rather than routing telemetry into only one dashboard or analysis tool, multiple independent consumer applications can subscribe to the Kafka topics. Each can focus on a different concern without changing the agent application or its instrumentation.


![Traceflux Kafka consumer architecture](images/traceflux_kafka_followup_architecture.png)

*Figure 1. Building on the Traceflux telemetry pipeline: Kafka makes agent telemetry available to independent downstream consumers.*

## Turning Kafka events into operational value

Once Traceflux publishes telemetry to Kafka, teams can connect the stream to the systems that best fit their requirements. The following are examples of downstream capabilities that can be built on top of the records; they are not features that Traceflux performs by itself.

## See problems as they unfold

A monitoring consumer can derive metrics such as request volume, error rates, tool latency, model latency and end-to-end workflow duration. These metrics can be exposed to Prometheus and visualized in Grafana. Engineers can use the dashboards to spot changes in behaviour and then inspect the related trace or session to understand the underlying sequence of operations.

The Traceflux dashboard example illustrates this pattern: a consumer reads Kafka records, derives operational metrics and exposes them for visualization. It is one possible consumer of the stream, rather than a required part of Traceflux.

## Understand the workflow, not just the span

Some questions require looking across many events rather than at one trace at a time. A stream-processing application, such as one built with Apache Flink or a Kafka consumer, can aggregate events over time windows, correlate activity across agents and calculate workflow-level measures.

For the customer-service example, a processing job could measure the time spent retrieving account information, identify repeated tool retries, or compare end-to-end latency across workflow paths. It could publish derived metrics or events to other Kafka topics for dashboards and applications to consume.

## Measure quality alongside execution

Execution telemetry can also be considered alongside evaluation results. A separate evaluator can consume relevant spans and scores, apply deterministic checks or model-based evaluation, and publish its results for further analysis.

This makes it possible to explore questions about quality and execution together: whether a particular tool failure affects the final response, whether a model or prompt update changes task success, or whether some workflow paths consistently produce better outcomes. Keeping evaluation in a separate consumer allows teams to evolve their evaluation approach without changing the telemetry pipeline.

## Keep the history. Find the patterns.

Real-time monitoring is only one requirement. Teams may also want to retain selected telemetry, compare behaviour across application releases, join execution data with business records or run offline analysis over historical workflows.

Kafka consumers can route the records to a data lake, warehouse or analytical store chosen for those needs. The storage and query technologies can evolve independently. Traceflux provides the telemetry stream; the downstream data platform is responsible for retention, querying and historical analysis.

## Turn signals into action—with control

A further step is to use telemetry to trigger investigation or operational workflows. For example, a monitoring consumer could raise an alert when a tool's error rate crosses a threshold. A diagnosis service could then inspect the spans associated with an affected session and identify which stage contributed to the failure. A separate response workflow could decide whether to retry, use a fallback or request human intervention.

These capabilities belong to downstream applications, not to Traceflux itself. Keeping capture and delivery separate from diagnosis and action allows teams to apply their own policies, permissions and safeguards.

## A foundation that grows with your system

The announcement post focused on making agent telemetry available as a correlated, normalized stream. This follow-up shows why that streaming boundary matters: the same Kafka topics can support several independent consumers, from dashboards and stream processing to evaluation, historical analysis and operational workflows.

Teams do not need to build all of these capabilities at once. They can begin by connecting a monitoring consumer, then add processing or storage as their requirements grow. The agent application and its instrumentation can remain largely unchanged while the downstream architecture evolves.

That is the role of Traceflux: provide a consistent path from existing agent instrumentation to Kafka, so teams can decide how to use their telemetry and extend it with the systems they already operate.

## Continue exploring Traceflux

- Traceflux announcement: https://traceflux-wiki.github.io/
- Source repository: https://github.com/IBM-Labs/traceflux
- User guide: https://github.com/IBM-Labs/traceflux/blob/main/USERGUIDE.md

