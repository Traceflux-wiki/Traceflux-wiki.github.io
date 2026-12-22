# Beyond the Traceflux Pipeline: Optional Uses for Agent Telemetry

*Examples of downstream applications users can build with the agent telemetry that Traceflux publishes to Kafka.*

## The next step begins where the stream ends

In the announcement post, we introduced Traceflux as an open-source, OpenTelemetry-native library that captures, correlates and normalizes AI agent telemetry, then publishes it to Apache Kafka. It makes activity across agents, tools and model interactions available as a continuous stream without asking teams to rebuild their existing instrumentation.

That is the scope of Traceflux: collecting and preparing agent telemetry, then delivering it to Kafka. Traceflux does not include the downstream consumers, dashboards, stream-processing jobs, evaluation services, data stores or operational workflows discussed in this post. Those are optional extensions that users can build or integrate separately, depending on their needs. This follow-up explores examples of what can be done with the data after Traceflux publishes it to Kafka.

Kafka separates telemetry production from telemetry consumption. Agent applications continue to run with their existing instrumentation, and Traceflux continues to capture and export their telemetry. Users can optionally connect independent downstream consumers to the Kafka topics, with each consumer using the same stream for a different operational or analytical purpose. These consumers are not part of the Traceflux pipeline; they are user-owned extensions built around its Kafka output.

## One customer request. Many moving parts.

Consider the customer-service workflow from the announcement post. One agent interprets a customer request, another retrieves account information, and a third performs an action. A coordinator connects these steps and returns a response.

From the application's point of view, this may look like one request. In practice, it can involve several agent executions, model calls, tool invocations and hand-offs. If the workflow stalls or returns an unexpected result, teams need to understand how those individual operations fit together.

Traceflux addresses the telemetry capture and delivery side of this problem. It preserves source attributes and trace relationships, adds normalized observation data and correlation context, and publishes the resulting records to Kafka. From there, users can choose to build or connect other applications that go beyond inspecting individual traces and answer broader workflow questions.

For example: How long does account retrieval usually take? Which tool is responsible for repeated failures? Are retries concentrated in one agent? Does a change to a prompt or model affect the overall workflow?

## The telemetry pipeline is in place. Now build beyond it.

The architecture introduced in the announcement post remains unchanged: agent applications produce telemetry through existing instrumentation; Traceflux captures, correlates, normalizes and exports it; Kafka makes the resulting records available to other systems. This is the complete Traceflux flow described here.

Anything beyond Kafka is optional. Users may build or integrate one or more independent consumer applications to subscribe to the topics and use the telemetry for their own purposes. These consumers extend the overall solution, but they are not included in Traceflux and are not required to use it. They can usually be added without changing the agent application or its instrumentation.

![Traceflux Kafka consumer architecture](images/traceflux_kafka_followup_architecture.png)

*Figure 1. Traceflux publishes agent telemetry to Kafka. The downstream consumers are illustrative optional extensions that users build or integrate; they are not included in Traceflux.*

## Turning Kafka events into operational value

With telemetry flowing from Traceflux into Kafka, users have the option to connect the topics to other systems that fit their requirements. The following sections are illustrative use cases—not built-in Traceflux features or components delivered as part of the Traceflux project. Users can implement them independently, adopt existing tools or skip them entirely.

## Example extension: Monitoring and dashboards

A user-built monitoring consumer could derive metrics such as request volume, error rates, tool latency, model latency and end-to-end workflow duration. Those metrics could be exposed to Prometheus and visualized in Grafana. Engineers could use such dashboards to spot changes in behaviour and then inspect the related trace or session to understand the sequence of operations. This monitoring stack would be a separate integration chosen and maintained by the user.

A dashboard built this way is simply one example of a downstream consumer. It is not required for Traceflux to capture or publish telemetry.

## Example extension: Workflow analytics and stream processing

Some questions require looking across many events rather than at one trace at a time. A user-developed stream-processing application, such as one built with Apache Flink or a Kafka consumer, could aggregate events over time windows, correlate activity across agents and calculate workflow-level measures.

For the customer-service example, an optional processing job could measure the time spent retrieving account information, identify repeated tool retries, or compare end-to-end latency across workflow paths. It could publish derived metrics or events to other Kafka topics for dashboards and applications to consume. The processing job and its outputs would be the user's extension, not Traceflux functionality.

## Example extension: Evaluation and quality analysis

Execution telemetry can also be considered alongside evaluation results. A separate, optional evaluator built by the user could consume relevant spans and scores, apply deterministic checks or model-based evaluation, and publish its results for further analysis.

This could help answer questions about quality and execution together: whether a particular tool failure affects the final response, whether a model or prompt update changes task success, or whether some workflow paths consistently produce better outcomes. Evaluation logic, models and result handling would all sit in a separate consumer and could evolve without changing the Traceflux telemetry pipeline.

## Example extension: Historical storage and analysis

Real-time monitoring is only one requirement. Teams may also want to retain selected telemetry, compare behaviour across application releases, join execution data with business records or run offline analysis over historical workflows.

A user-built Kafka consumer could route selected records to a data lake, warehouse or analytical store. The storage and query technologies can evolve independently. Traceflux provides the telemetry stream; the separately selected data platform is responsible for retention, querying and historical analysis.

## Example extension: Diagnosis, alerting and operational workflows

Users could also build applications that use telemetry to trigger investigation or operational workflows. For example, a separately implemented monitoring consumer could raise an alert when a tool's error rate crosses a threshold. A diagnosis service could then inspect the spans associated with an affected session and identify which stage contributed to the failure. Another user-defined workflow could decide whether to retry, use a fallback or request human intervention.

Alerting, diagnosis and remediation are not provided by Traceflux. They are optional downstream applications that users must design, deploy and operate, with their own policies, permissions and safeguards. Traceflux remains independent of those decisions.

## Extend the data when and where you need it

The announcement post focused on making agent telemetry available as a correlated, normalized stream in Kafka. That stream can be useful on its own as an integration point. If a team's requirements call for more, it can optionally build or connect downstream consumers for dashboards, stream processing, evaluation, historical analysis or operational workflows.

None of these extensions is mandatory, and none is included in the Traceflux project by default. Teams can choose the use cases that matter to them, use existing tools or build their own consumers, and add them incrementally. The agent application and its instrumentation can remain largely unchanged while those independent downstream components evolve.

Traceflux remains focused on capturing, correlating, normalizing and delivering agent telemetry to Kafka. Everything described after that point—monitoring, analytics, evaluation, storage, diagnosis and action—is an optional user extension. The examples in this post illustrate possible ways to use the data; they should not be read as capabilities included in Traceflux.

## Continue exploring Traceflux

- Traceflux announcement: https://traceflux-wiki.github.io/
- Source repository: https://github.com/IBM-Labs/traceflux
- User guide: https://github.com/IBM-Labs/traceflux/blob/main/USERGUIDE.md


