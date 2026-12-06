# Developer guide

Use the pinned Python and Node versions, `uv sync --locked`, and the [development commands](commands.md). Startup requires a decision-model credential. [Deployment](deployment_guide.md) lists settings.

## Assessment flow

```mermaid
flowchart LR
    C[Capture or HTTP ingest] --> D[(SQLite)]
    D --> W[Polling worker]
    W --> M[Decision model]
    M --> W
    W -->|Assessments, interventions, and progress| D
    D --> A[Assessment API]
    D <-->|Traces and models| X[discover-model]
```

One worker visits each ready case per pass, then waits 1 second. A resolved target and new ingested sequences or a changed target revision make a case ready. It is skipped while its batch is open. Calls are synchronous, so inference delays other cases.

`process_case` loads ingested speech and the target in a read transaction. `batch_end` ends a batch at the target's last observation once another speaker's observation arrives, or at a speaker change after `DECISION_MAX_BATCH_TURNS` turns, when its speech spans `DECISION_MAX_BATCH_SECONDS`, or when nothing has arrived for `DECISION_IDLE_SECONDS`. The turn limit bounds the number of topic questions. A request that still exceeds the provider token limit can be rejected as `max_tokens_exceeded`. `build_snapshot` adds speech ending within `DECISION_CONTEXT_SECONDS` before the batch as context. Decisions use the speaker labels speech arrived with. Revisions are not read.

Inference runs outside database transactions. On success, the assessment, classifications, any intervention, and progress commit together. `evaluated_at` is the snapshot capture time. `completed_at` is recorded before saving, not after commit. A target change during inference preserves the decision under its original assignment and leaves the new target pending. A request the provider rejects (400 or 422) is logged as `batch.rejected` and its batch skipped without an assessment. Other failures leave progress unchanged and retry on the next poll, without an attempt limit or backoff. After a restart, the worker reads unfinished work from stored progress and issues a new provider request. It cannot resume an interrupted provider call.

## Questions and results

The decision-model adapter calls a pinned model version through the provider SDK with a 30-second HTTP timeout and no SDK retries. `services/decision/` contains batching, context, question construction, answer conversion, and prompt wording. The adapter trusts typed SDK responses.

`turns` groups new speech into turns: consecutive observations from one speaker in time order. Each turn gets topic scores and a primary-topic choice. Only target turns get the seven behavior scores and hostility intensity. Question keys and classifications use the turn's first observation, and the listing rebuilds turns from the assessment's sequence range. When the batch has new target speech, one action question considers the surrounding conversation, including apologies and clarification. Other batches get no action question.

`store_assessment` retains raw answers in relational tables and the request as JSON. `report_observation` selects scores at the assessment's stored threshold (0.7), sorts labels, and reports an unselected primary topic as `unknown`. An `intervene` action also stores an intervention in the same transaction. `create_intervention` takes its message from a fixed table keyed by the strongest target behavior at the threshold, or a general message when none qualifies.

## Discovery

`uv run discover-model` runs outside the server against the configured database (ADR 016). `services/discovery/` computes. `services/model/` stores and reads models.

`trace` turns a case's assessments for its current target revision into events: each topic at the threshold the first time it appears, then `undesired_behavior` at the first assessment with criticism, contempt, cruelty, defensiveness, stonewalling, or interruption, without that assessment's topics. It also returns the assessments it used. `discover_rules` runs pm4py Declare discovery on the traces that end in `undesired_behavior` and keeps the topics that preceded it in all of them. Fewer than 3 such traces give no model. The command computes outside its single write transaction, and each run stores a new model.

Once a batch closes, `find_evidence` reads the newest model and checks the case's trace from earlier assessments with `matches_rules`, which adds `undesired_behavior` and runs Declare conformance. A model without topics, a partial match, or an ended trace gives no evidence. The adapter puts evidence only in the action question, with a wider `intervene` option, and records it under `evidence` in the stored request rather than in the shared state.

## Storage and capture

See the [schema](schema.md). Times are UTC microseconds in storage and aware timestamps in responses. Append-only triggers protect observations, revisions, target assignments, assessments, classifications, and discovered models.

Ingested observations have a sequence and receipt time. Corrected observations reference a speaker revision. `replaced_observation` links it to the ingested rows it replaces. Classifications reference exact observation keys. Revisions are records only. Decisions, target selection, and polling ignore them.

`target_assignment` records speaker-label changes. Speaking order uses ingested speech. Selecting a label clears that order. Assessments reference the assignment they used. Each stored intervention references one `intervene` assessment. `is_pending` defines pending for delivery, listing, and the derived status: unsent, under the current target revision, newer than 60 s, and not followed by a later assessment of the target's speech. Other unsent interventions are `expired`. Delivery marks one sent once.

Capture stores each final turn and revision batch before notifying the browser. Opening the transcription session is retried after 1 s and 2 s when the provider is unavailable or times out. Nothing streams until it opens. A dropped session is not reopened, because a new session restarts speaker labels. Finals and corrections share `build_observations`. IDs include session, turn, word span, and label. Storage runs in a thread pool. `LevelMeter` measures 20 ms frames. `PCMBuffer` preserves the provider's minimum packet size. The [API reference](api.md#live-capture-stream) defines the wire protocol.

## Tests

Follow [AGENTS.md](../AGENTS.md): explicit scenario data, isolated unit tests, integration tests for real storage and transport, and at least 95% unit-only branch coverage. Provider doubles test application behavior, not model accuracy. JavaScript tests use browser doubles. Check microphone access and Stop separately in a browser.
