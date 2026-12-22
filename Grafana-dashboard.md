# Beyond Kafka: Building on Traceflux Agent Telemetry

*How downstream Kafka consumers can turn the telemetry published by Traceflux into monitoring, workflow analytics, evaluation and operational applications.*

## The next step begins where the stream ends

In the announcement post, we introduced Traceflux as an open-source, OpenTelemetry-native library that captures, correlates and normalizes AI agent telemetry, then publishes it to Apache Kafka. It makes activity across agents, tools and model interactions available as a continuous stream without asking teams to rebuild their existing instrumentation.

That pipeline is already in place: Traceflux handles telemetry capture and delivery, and Kafka holds the stream for downstream use. This follow-up starts at that point. The question is what teams can build on the Kafka data once Traceflux has published it.

Kafka separates telemetry production from telemetry consumption. Agent applications continue to run with their existing instrumentation, and Traceflux continues to capture and export their telemetry. Downstream consumers can then subscribe to the Kafka topics independently, each using the same stream for a different operational or analytical purpose.

## One customer request. Many moving parts.

Consider the customer-service workflow from the announcement post. One agent interprets a customer request, another retrieves account information, and a third performs an action. A coordinator connects these steps and returns a response.

From the application's point of view, this may look like one request. In practice, it can involve several agent executions, model calls, tool invocations and hand-offs. If the workflow stalls or returns an unexpected result, teams need to understand how those individual operations fit together.

Traceflux already addresses the telemetry capture and delivery side of this problem. It preserves source attributes and trace relationships, adds normalized observation data and correlation context, and publishes the resulting records to Kafka. The focus now shifts to what downstream applications can do with that stream: go beyond inspecting individual traces and answer broader workflow questions.

For example: How long does account retrieval usually take? Which tool is responsible for repeated failures? Are retries concentrated in one agent? Does a change to a prompt or model affect the overall workflow?

## The telemetry pipeline is in place. Now build beyond it.

The architecture introduced in the announcement post remains unchanged: agent applications produce telemetry through existing instrumentation; Traceflux captures, correlates, normalizes and exports it; Kafka makes the resulting records available to other systems.

The next layer sits after Kafka. Multiple independent consumer applications can subscribe to the topics and use the same telemetry for different purposes. This extends the overall architecture beyond the Traceflux-to-Kafka pipeline—not Traceflux's capture or export responsibilities. These consumers can be added without changing the agent application or its instrumentation.

![Traceflux Kafka consumer architecture](images/traceflux_kafka_followup_architecture.png)

*Figure 1. Traceflux publishes agent telemetry to Kafka; independent downstream consumers build on that stream.*

## Applications of Traceflux telemetry

With telemetry already flowing from Traceflux into Kafka, teams can connect the Kafka topics to the systems that best fit their requirements. The applications below are optional examples of what users can build or integrate after Traceflux publishes telemetry to Kafka. They are not included in Traceflux, and teams can choose the ones that fit their needs.

### Monitoring and observability

A monitoring consumer can derive metrics such as request volume, error rates, tool latency, model latency and end-to-end workflow duration. These metrics can be exposed to Prometheus and visualized in Grafana. Engineers can use the dashboards to spot changes in behaviour and then inspect the related trace or session to understand the underlying sequence of operations.

The Traceflux dashboard example illustrates this pattern: a consumer reads Kafka records, derives operational metrics and exposes them for visualization. It is one possible consumer of the stream, rather than a required part of Traceflux.

### Workflow analytics

Some questions require looking across many events rather than at one trace at a time. A stream-processing application, such as one built with Apache Flink or a Kafka consumer, can aggregate events over time windows, correlate activity across agents and calculate workflow-level measures.

For the customer-service example, a processing job could measure the time spent retrieving account information, identify repeated tool retries, or compare end-to-end latency across workflow paths. It could publish derived metrics or events to other Kafka topics for dashboards and applications to consume.

### Evaluation and quality measurement

Execution telemetry can also be considered alongside evaluation results. A separate evaluator can consume relevant spans and scores, apply deterministic checks or model-based evaluation, and publish its results for further analysis.

This makes it possible to explore questions about quality and execution together: whether a particular tool failure affects the final response, whether a model or prompt update changes task success, or whether some workflow paths consistently produce better outcomes. Keeping evaluation in a separate consumer allows teams to evolve their evaluation approach without changing the telemetry pipeline.

### Historical analysis and data retention

Real-time monitoring is only one requirement. Teams may also want to retain selected telemetry, compare behaviour across application releases, join execution data with business records or run offline analysis over historical workflows.

Kafka consumers can route the records to a data lake, warehouse or analytical store chosen for those needs. The storage and query technologies can evolve independently. Traceflux provides the telemetry stream; the downstream data platform is responsible for retention, querying and historical analysis.

### Diagnosis and operational automation

A further step is to use telemetry to trigger investigation or operational workflows. For example, a monitoring consumer could raise an alert when a tool's error rate crosses a threshold. A diagnosis service could then inspect the spans associated with an affected session and identify which stage contributed to the failure. A separate response workflow could decide whether to retry, use a fallback or request human intervention.

These capabilities belong to downstream applications, not to Traceflux itself. Keeping capture and delivery separate from diagnosis and action allows teams to apply their own policies, permissions and safeguards.

## A foundation that grows with your system

The announcement post focused on making agent telemetry available as a correlated, normalized stream. This follow-up shows why that streaming boundary matters: the same Kafka topics can support several independent consumers, from dashboards and stream processing to evaluation, historical analysis and operational workflows.

Teams do not need to build all of these capabilities at once. They can begin by connecting a monitoring consumer, then add processing or storage as their requirements grow. The agent application and its instrumentation can remain largely unchanged while the downstream architecture evolves.

Traceflux remains focused on capturing, correlating, normalizing and delivering agent telemetry to Kafka. The opportunity described here begins downstream: teams can build on that stream with the processing, storage, analytics and operational systems they already use.

## Continue exploring Traceflux

- Traceflux announcement: https://traceflux-wiki.github.io/
- Source repository: https://github.com/IBM-Labs/traceflux
- User guide: https://github.com/IBM-Labs/traceflux/blob/main/USERGUIDE.md


