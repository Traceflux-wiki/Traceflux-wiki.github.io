# From Traces to Insight: Turning TraceFlux Data into Live Metrics with Kafka, Flink and Grafana

*How a stream of agent traces becomes a dashboard you can read at a glance, and a data source you can reuse everywhere else.*

---

## Why we wrote this

If you have ever run a team of AI agents, you know the feeling. A user asks a question, a coordinator agent hands work to three other agents, each one calls a few tools and a few models, and an answer comes back. Sometimes it is fast and right. Sometimes it is slow. Sometimes it is wrong, and nobody can tell where it went off track.

You can open a single trace and read it like a story. That works for one run. It does not work when you have a thousand runs an hour, and the questions you really want answered are about *patterns*:

- Is any tool failing more than usual?
- Which agent is getting slower?
- Are agents bouncing the same request back and forth?
- How many steps does a typical request take, and is that number creeping up?

Answering those questions means turning individual events into numbers that update continuously. That is what this post is about.

---

## Where TraceFlux fits

[TraceFlux](./blog-announcing-traceflux.md) gives multi-agent systems a common way to report what they are doing. Every agent step, tool call and model call is captured as a *span*, and those spans are published to Kafka on a topic called `traceflux.spans`. Each span says who did something, what it was, how long it took, whether it succeeded, and which conversation it belonged to.

This is a good place to start, for three reasons:

1. **One format for everything.** It does not matter which framework or which team built the agent. The spans look the same, so one set of metrics works for all of them.
2. **Kafka keeps the history.** Events are stored in order and can be read by many consumers. A new dashboard, alert or analysis can read the same data without touching the agents.
3. **Nothing in the agents has to change.** Metrics are computed *outside* the agent code, from the stream.

In short, TraceFlux gets the raw facts into Kafka. The rest of this post is about what you build on top of them.

---

## The pipeline at a glance

The `traceflux-grafana-dashboard` project is a ready-made example of that "what you build on top". It is deliberately simple:

```
 Your agents
     │  (TraceFlux)
     ▼
 Kafka  ── traceflux.spans
     │
     ▼
 Metrics step  ── counts, durations, errors, flows
     │
     ▼
 Prometheus  ── stores the numbers over time
     │
     ▼
 Grafana  ── the dashboard
```

Here is what each stage does in plain terms.

**Kafka** holds the stream of spans.

**The metrics step** reads those spans and keeps running tallies: how many spans of each kind, how many failed, how long they took, which step led to which. The dashboard project ships with a small exporter that does this, and it is the quickest way to get a first dashboard on screen. It is also the step you outgrow first, which is where Flink comes in (next section).

**Prometheus** is a time-series database. It asks the metrics step for its current numbers every few seconds and remembers them, so you can look at trends instead of just "right now".

**Grafana** draws the pictures. The provisioned *TraceFlux Spans Dashboard* includes:

- headline counters: total spans, error spans, unique sessions, unique traces, workflow runs and LLM calls;
- breakdowns by span type (agent, tool, model) and by status;
- tool and agent activity by name;
- latency percentiles for tools, model calls and whole workflows;
- success versus error outcomes for full workflow runs;
- a **session flow diagram**, where you pick a session and see which agent called which tool and model, with errors highlighted.

To try it, start the stack, open Grafana on port 3005, and pick the TraceFlux Spans Dashboard. If agents are producing spans, you will see numbers move within seconds.

---

## Where Flink comes in

A simple exporter is perfect for counts and durations. But some of the most useful questions are not about single spans. They are about *what happened over a window of time* or *over a whole conversation*:

- "What is this tool's failure rate over its last 50 calls?"
- "Did this request call the same agent three times?"
- "How many agents were affected downstream when that tool failed?"

Those need a system that remembers context, works through events in order, and keeps running without losing its place if something restarts. That is exactly what **Apache Flink** is built for. It reads from Kafka continuously, keeps state for each tool, agent or conversation, and writes results back to Kafka as new topics.

The pattern is the same for every metric, which is what makes it approachable:

1. **Read** events from Kafka.
2. **Group** them by whatever you care about: a tool, an agent, or one conversation.
3. **Remember** a little about each group, such as the last N calls or the list of agents seen so far.
4. **Calculate** the number when something changes.
5. **Publish** the result to a Kafka topic, one topic per metric.

From there, Prometheus and Grafana pick it up exactly as before, and so can anything else that can read Kafka.

---

## The kinds of metrics you can build

The companion `multi-agent-metrics` project is a collection of Flink jobs that follow the pattern above. Each job is a small file, and a single manifest (`metrics.yaml`) lists which ones are switched on. Adding a metric means writing one job and adding one entry to that list; turning one off means flipping `enabled: false`.

It helps to think of the metrics in layers, from "how is this one thing doing" up to "how well did the whole system do".

### 1. Health of individual tools and agents

These watch a single tool or agent over a sliding window of recent calls.

| Metric | Question it answers |
|---|---|
| Tool health | Is this tool up, and what is its recent failure rate? |
| Tool latency | Is this tool getting slower? |
| Agent health | Is this agent completing its work reliably? |
| Agent latency | How long does this agent take, recently? |

### 2. Efficiency of a single request

These look at one conversation from start to finish and ask whether the system worked sensibly.

| Metric | Question it answers |
|---|---|
| Average steps | How much work did it take to satisfy this request? |
| Agent loop index | Were agents called repeatedly for the same request? |
| Unnecessary path ratio | How much of the work turned out to be wasted? |
| Compactness | Was the request solved in few steps? |
| API call efficiency | How many tool calls did it cost, and is that drifting? |
| Delegation efficiency | Did the coordinator hand work to the right agents? |
| Task completion rate | Did the request reach a successful end? |

### 3. Impact and risk

| Metric | Question it answers |
|---|---|
| Failure fan-out | When a tool fails, how many agents downstream are affected? |
| Safety violations | Did any agent use a tool or delegate to an agent it should not? |

### 4. Quality and judgement

These go beyond counting and timing.

| Metric | Question it answers |
|---|---|
| Tool routing confidence | Does the tool the agent chose actually fit what the user asked for? |
| Agent activation accuracy | Did the right agent and tool path get used for this intent? |
| LLM judge | How clear was the communication, how good was the planning, how good was the final answer (scored 1 to 5)? |

A few of these call a language model to act as a judge, so they need model credentials and can be switched off independently. The others need nothing beyond the event stream.

Because every job publishes to its own `metric_*` topic, you can mix and match. A team that only cares about tool reliability enables four jobs. A team doing a deeper evaluation enables all sixteen.

---

## What it looks like in practice

Take the "agent loop index" as a concrete example. The idea is simple: of all the times an agent was called during one request, how many were repeats?

If a coordinator calls the inventory agent, then the payment agent, then the inventory agent again, that is three calls and one repeat, so the loop index is about 0.33. A value near zero means a clean hand-off. A value that creeps upward across many requests suggests agents are retrying or going in circles, and it is time to look at a few traces.

The Flink job for this does very little: it listens for "agent A sent a message to agent B" events, keeps a tally per conversation, and publishes one result when the conversation ends. The same shape, with a different tally, gives you most of the other metrics above.

---

## Using the Kafka data in other ways: Flink SQL

Not everything needs a custom job. For many questions, **Flink SQL** is enough, and it is much friendlier. You describe the topic as a table, then ask questions in SQL. Flink keeps the answer up to date as new spans arrive.

Here is a simplified example: the error rate of each tool, per minute.

```sql
-- Describe the Kafka topic as a table
CREATE TABLE spans (
  trace_id    STRING,
  span_id     STRING,
  name        STRING,
  session_id  STRING,
  duration_ns BIGINT,
  status_code STRING,
  start_time  TIMESTAMP(3),
  WATERMARK FOR start_time AS start_time - INTERVAL '5' SECOND
) WITH (
  'connector' = 'kafka',
  'topic'     = 'traceflux.spans',
  'properties.bootstrap.servers' = 'kafka:9092',
  'format'    = 'json',
  'scan.startup.mode' = 'earliest-offset'
);

-- Error rate per tool, per minute
SELECT
  window_start,
  name,
  COUNT(*)                                             AS calls,
  SUM(CASE WHEN status_code = 'ERROR' THEN 1 ELSE 0 END) AS errors
FROM TABLE(
  TUMBLE(TABLE spans, DESCRIPTOR(start_time), INTERVAL '1' MINUTE))
WHERE name LIKE 'execute_tool%'
GROUP BY window_start, window_end, name;
```

*(Field names are simplified for readability; match them to your span schema.)*

Swap the `SELECT` for an `INSERT INTO` another Kafka table and the result becomes a new topic that any other tool can use. A few other things that are one query away:

- **Slowest model calls**: group by model name and compute the 95th percentile of duration.
- **Cost watch**: count model calls per session and flag sessions over a limit.
- **Noisy neighbours**: find the sessions that produce the most errors.
- **Join with other data**: combine spans with a "who is this user" or "which team owns this agent" table, so dashboards can be sliced by team.

---

## More ideas with newer technology

Once the spans are a clean, shared stream, a lot of options open up. None of these require changes to your agents.

**Alerts before anyone complains.** Grafana can alert on any Prometheus number, such as "tool failure rate above 20% for five minutes". Flink can go further and spot a *pattern* in the stream, like "agent A failed, then agent B retried three times, then the request timed out", using its pattern-matching support (`MATCH_RECOGNIZE` in Flink SQL).

**A long-term history.** Write the metric topics, or the raw spans, into an open table format such as Apache Iceberg. Now you can ask month-over-month questions, compare versions of an agent, or build evaluation datasets, using the same SQL skills.

**Models in the pipeline.** Recent Flink releases let SQL call a model directly. That makes it possible to label spans as they flow past, for example classifying an error message into a category, without a separate service. The LLM-judge metric above is a heavier version of the same idea.

**A shared schema.** As more teams publish spans, a schema registry with Avro or Protobuf keeps everyone honest about field names and types, so a new field does not silently break a dashboard.

**Closing the loop.** Metric topics are just Kafka topics, so an agent, or a small "operator" agent, can subscribe to them. A rising loop index or failure rate can trigger a remediation step, such as switching to a backup tool or paging a human. That is the point where observability starts feeding back into the system it is watching.

**Other views.** The same topics can feed the Streamlit dashboard from the metrics suite, a log pipeline with Loki, or a notebook for ad-hoc analysis. Kafka does not care who is reading.

---

## Getting started

1. **Produce spans.** Instrument your agents with TraceFlux so spans land on `traceflux.spans`.
2. **Start the dashboard.** In `traceflux-grafana-dashboard`, run `python setup_kafka.py`, then open Grafana at `http://localhost:3005` (admin / admin).
3. **Add Flink when you want more.** Bring up the metrics suite, check which jobs are running in the Flink UI, and watch the `metric_*` topics fill in.
4. **Pick your metrics.** Edit `metrics.yaml` to turn jobs on or off, and add your own with one small file and one list entry.
5. **Try a SQL query.** Define the `spans` table above in the Flink SQL client and start asking your own questions.

---

## Wrapping up

Traces tell you what happened in one run. Metrics tell you what is happening across all of them. TraceFlux puts every span on a common Kafka topic; a metrics layer, whether a light exporter or a set of Flink jobs, turns that stream into numbers; Prometheus and Grafana make those numbers visible; and because it all lives in Kafka, the same data is ready for SQL, alerts, long-term analysis and even automated remediation.

Start with the dashboard. Add a Flink job when you need to understand a conversation rather than a single call. And when someone asks "is the agent system healthy?", you will have an answer that does not involve scrolling through logs.
