# BenBen: shared world state and coordinated work

Engineering design · November 8, 2026

BenBen turns observations of a place into inspectable beliefs, assigns work against those beliefs, and checks the physical result. The first application is route and maintenance inspection. The same interfaces support other tasks involving people and mobile sensors.

This is a proposed architecture with illustrative configurations. [The status ledger](../STATUS.md) records what ran; [the ambitious specification](../turbo/SPEC.md) supplies the product context. Model names below identify current integration choices, not a prediction about the 2032 model market.

## 1. System graph

```mermaid
flowchart TB
  subgraph Sources[Physical world and reports]
    Dog[Go2: RGB, LiDAR, body pose]
    Other[Phone video and fixed cameras]
    People[People: requests and work reports]
  end
  subgraph Edge[Mac edge process]
    Capture[Capture adapters: timestamps, frame IDs, calibration]
    Archive[Append-only episode files]
    Gate[Quality gate and keyframe selection]
  end
  Dog --> Capture
  Other --> Capture
  People --> Events
  Capture --> Archive
  Capture --> Gate
  subgraph Compute[Perception workers: local CPU and remote models]
    Geometry[Pose alignment, geometry and occupancy]
    Vision[Segmentation, association and change detection]
    Reason[Visual reasoning with evidence references]
  end
  Gate --> Geometry
  Gate --> Vision
  Vision --> Reason
  subgraph State[Shared state service]
    Events[Event log and ingestion API]
    Evidence[Evidence index and immutable media references]
    Belief[Temporal scene graph and belief projection]
    Tasks[Task graph and execution state]
  end
  Archive --> Evidence
  Geometry --> Events
  Reason --> Events
  Events --> Belief
  Evidence --> Belief
  Belief --> Planner[Task planner: missing evidence, value, cost, permissions]
  Planner --> Tasks
  Tasks --> Executor[Durable executor: leases, retries, idempotency]
  Executor --> Inspect[Inspection request]
  Executor --> Assign[Human or service adapter]
  Executor --> Skill[Optional robot skill adapter and motion guard]
  Inspect --> Capture
  Assign --> People
  Skill --> Dog
  Events --> Verify[Outcome verifier: identity, coverage, freshness, predicate]
  Evidence --> Verify
  Tasks --> Verify
  Verify --> Events
  Belief --> API[Query API and subscriptions]
  Tasks --> API
  Evidence --> API
  API --> UI[Twin, camera, timeline and workflow dashboard]
  Archive --> Replay[Replay and simulation evaluation]
  Replay --> Registry[Versioned model and policy candidates]
  Registry -. shadow evaluation then promotion .-> Compute
```

**Execution boundary:** the current dog remains human-piloted. The optional skill adapter is a separate deployment capability, disabled in the configuration below. A replay worker cannot obtain a robot command connection.

## 2. Service and model choices

Keep one application process and local storage until concurrent operators or durable external work justify splitting services. These are starting choices, not a requirement to install every row.

| Responsibility | First implementation | Expansion path / method | Evidence and integration boundary |
|---|---|---|---|
| Robot capture | Existing listen-only WebRTC recorder in `capture/` | Adapter producing the same envelope for live and replay | Camera, LiDAR and pose capture ran; see status ledger. Preserve source and receive clocks. |
| Robot middleware | Existing capture adapter | Evaluate [DimOS](https://github.com/dimensionalOS/dimos) for sensor and skill composition | Its live connection failed in our recorded trial. Inspect lifecycle motion side effects before adopting a blueprint. |
| Media archive | Run directory: video, clouds, poses, manifest | Object storage behind an S3-compatible interface, content hashes and signed access | Copy bytes once; derived artifacts reference their parent inputs. No cloud upload required for local replay. |
| App / queries | Existing Python app and SQLite evidence store | API service plus PostgreSQL; tenant permissions on every query | [PostgreSQL row policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) are a possible enforcement layer, not enabled automatically. |
| Temporal graph | Relational entity, relation, observation and task tables | Materialized graph views; introduce a graph database only for demonstrated traversal needs | SQL remains authoritative initially. Embedding similarity proposes matches; it does not establish identity. |
| Visual reasoning | Existing Meta adapter: `muse-spark-1.3` | Provider interface: schema-constrained triage, evidence citations, selective escalation | Endpoint/model from `app/copilot.py`; live triage in status ledger. Model output must pass local validation. |
| Object localization | Existing `sam-3.1` API adapter | Optional [SAM 2](https://github.com/facebookresearch/sam2) worker for local/video segmentation | Recorded SAM output was boxes. Store masks only when actually returned; do not relabel boxes as masks. |
| Geometry | Recorded LiDAR + body pose; explicit per-run coordinate frame | Registration, robust ICP, pose graph, occupancy/free-space updates | Test whether each cloud is already in a world frame before transforming it. No double transformation. |
| Reconstruction | Offline [MapAnything](https://github.com/facebookresearch/map-anything) trial | Metric alignment to trusted geometry; splats as an appearance layer | Reconstruction does not establish contact physics, free space or navigability by itself. |
| Sensor visualization | Current workbench; optional [Rerun](https://rerun.io/docs/overview/what-is-rerun) view | Synchronized camera, transforms, cloud and annotations | Preserve the distinction between capture time and playback time. |
| Workflow execution | SQLite task states plus append-only transitions and an outbox | [Temporal](https://docs.temporal.io/workflow-execution) when waits, recovery and distributed workers become substantial | Persist decisions; side-effecting adapters use idempotency keys and reconcile uncertain receipts. |
| Physics / task simulation | [MuJoCo](https://mujoco.readthedocs.io/en/stable/overview.html) scene with simple collision geometry | Gym-style reset/step task wrapper; cloud batches after measuring requirements | Use the Mac for small replay/simulation experiments; no promise of a particular real-time factor. |
| Learned action policy | None required for inspection demo | [OpenPI](https://github.com/physical-intelligence/openpi) only for an embodiment-compatible manipulation experiment | A pi0/pi0.5 checkpoint is not an established Go2 locomotion controller. Require matching actions, observations, data and evaluation. |
| Training compute | No training in the initial runtime | On-demand Linux GPU worker with pinned image and checkpoint hash | Choose GPU from measured memory use, including activations; no assumed 8 GB fit or reserved cloud credits. |

## 3. Contracts and state semantics

```text
Observation
  id, episode_id, source_id, source_time, receive_time, clock_uncertainty
  frame_id, pose_ref, calibration_version, media_uri, content_hash
  quality {blur, illumination, coverage}, permissions

Claim
  id, entity_id, predicate, value, valid_time, recorded_time
  evidence_ids[], method_version, confidence_kind, score, supersedes_id?

Task
  id, family, goal_predicate, scope, dependencies[], state_version
  assignee, allowed_actions[], deadline, budget, verification_policy

ActionAttempt
  id, task_id, idempotency_key, expected_state_version
  request, receipt, status, retry_count, reconciliation_status

Verification
  task_id, evidence_ids[], identity_check, coverage_check, freshness_check
  predicate_result, decision {verified, unresolved, conflict}, policy_version
```

Use separate **observation time** and **ingestion time** so a delayed upload cannot overwrite newer physical evidence. Treat identity associations as revisable hypotheses. Keep contradictory observations and their viewpoints; a cart beside the ramp and a cart on the ramp may be different hypotheses.

The initial belief projection is a rule-based state machine: `unknown`, `supported_blocked`, `supported_clear`, `conflicting`, with a separate `stale` flag. “Too dark” describes an observation, not the physical state. A previous blockage remains the last supported state, but its age stays visible. Clear status expires according to task-specific freshness rules.

A future probabilistic estimator could use:

```text
b_t(x) ∝ p(o_t | x) ∫ p(x | x', u_(t-1)) b_(t-1)(x') dx'
```

Here `x` includes geometry, object state and task-relevant conditions. This requires specified transition/observation models and calibration; an LLM's self-reported confidence is not a posterior. Correlated frames from one pass do not count as independent confirmations.

For inspection planning, rank allowed actions by estimated task-loss reduction:

```text
a* = argmax_a [ E(loss_before - loss_after | a) - λ cost(a) - μ risk(a) ]
```

Start with an explainable priority score for unresolved issues, age, route relevance and acquisition cost. Log its terms. Learn a richer estimator only after collecting decision outcomes.

## 4. Task sequence: inspect, assign, verify

```mermaid
sequenceDiagram
  autonumber
  actor User as Resident or operator
  participant W as Workflow service
  participant B as Shared world state
  participant P as Planner
  participant S as Sensor or human pilot
  participant V as Perception and verifier
  participant M as Maintenance service
  User->>W: Check step-free route R7 before departure
  W->>B: Read route, observations, unresolved issues
  B-->>W: Old clear view and unresolved cart report
  W->>P: Plan inspection under permissions and budget
  P-->>W: Inspect ramp from viewpoint A
  W->>S: Request capture with place and coverage goal
  S->>V: Frame, pose, clock and quality metadata
  V-->>B: Occluded view; no clearance evidence
  B-->>W: Missing coverage remains
  W->>P: Revise inspection step only
  P-->>W: Request viewpoint B or phone assistance
  W->>S: Capture missing region
  S->>V: Usable evidence of cart on ramp
  V-->>B: Supported blockage with evidence IDs
  W->>User: Propose removal task and route warning
  User->>W: Approve service request
  W->>M: Submit once with idempotency key
  M-->>W: Receipt; later reports done
  W->>S: Request fresh post-work inspection
  S->>V: Follow-up observation
  alt Adequate coverage supports removal
    V-->>B: Verified resolution and validity window
    B-->>W: Update route state
    W-->>User: Resolution with evidence link
  else Obstructed, stale, mismatched or incomplete
    V-->>B: Unresolved or conflicting
    W-->>User: Keep issue open; explain missing evidence
  end
```

## 5. Swimlanes: who owns each transition

```mermaid
flowchart LR
  subgraph Human[Resident and operator]
    H1[State goal]
    H2[Resolve ambiguity or approve request]
    H3[Review outcome]
  end
  subgraph Coordination[Planner and durable executor]
    C1[Create task and snapshot dependencies]
    C2[Choose inspection]
    C3[Dispatch service task]
    C4[Schedule recheck]
    C5[Publish verified result]
  end
  subgraph Sensing[Human pilot and sensor adapters]
    S1[Acquire requested view]
    S2[Acquire post-work view]
  end
  subgraph Knowledge[Perception, memory and verifier]
    K1[Associate place and assess coverage]
    K2[Update evidence-backed condition]
    K3[Test closure predicate]
  end
  subgraph Service[Maintenance worker or external system]
    M1[Accept assignment]
    M2[Perform work and report]
  end
  H1 --> C1 --> C2 --> S1 --> K1
  K1 -->|insufficient| C2
  K1 -->|usable| K2 --> H2 --> C3 --> M1 --> M2 --> C4
  C4 --> S2 --> K3
  K3 -->|unresolved| C2
  K3 -->|verified| C5 --> H3
```

Persist transitions using compare-and-swap against `state_version`. Cancel or supersede only steps whose dependencies changed. After a worker crash, reconstruct task state from committed events. A service timeout after submission enters reconciliation; blindly resubmitting could create duplicate work orders. A robot command timeout never triggers an automatic physical retry.

## 6. Sample task families

| Family | Task primitives | Example | Closure evidence / important failure |
|---|---|---|---|
| Inspect access | locate → observe → measure → classify | Is the ramp obstructed before departure? | Usable coverage of the relevant corridor; object class alone cannot establish required clearance. |
| Verify maintenance | retrieve issue → assign → wait → revisit → compare | Remove the cart and check the ramp | Fresh evidence at the same place; a “done” report only triggers reinspection. |
| Scout ahead | select checkpoints → inspect → age results → publish | Check the route from entrance to pickup | Report checked segments and unknown gaps; avoid a blanket safe-route conclusion. |
| Resolve ambiguous instruction | retrieve context → ask → bind referent | “Check that entrance” when there are two | User-selected place/entity; stale context must not silently select another entrance. |
| Inventory / find | search → associate → confirm → report | Locate the shared wheelchair or equipment cart | Evidence of the requested asset, within permitted areas; distinguish similar objects. |
| Human-robot handoff | reserve workspace → request acknowledgement → observe → release | A worker clears a corridor before a robot passes | Explicit handoff and appropriate occupancy checks; no inferred consent from silence. |
| Scheduled reinspection | monitor age → prioritize → inspect → compare | Recheck an entrance after a delivery window | Coverage and time-specific condition; late evidence is not current evidence. |
| Environmental investigation | detect anomaly → request another modality → corroborate | Investigate possible wet or icy ground | Dedicated sensing and validated task method required; RGB/LiDAR appearance alone cannot confirm ice. |

The reusable primitives are `observe`, `associate`, `retrieve`, `ask`, `measure`, `compare`, `assign`, `wait`, `verify`, and `publish`. `navigate` and `manipulate` require separately enabled physical adapters. Each primitive declares inputs, outputs, timeout, permission scope and evidence requirements.

## 7. Illustrative configuration

This YAML is a design example, **not a supported launcher configuration**. Numbers are initial tuning values, not achieved performance or calibrated safety thresholds. Pin package versions and model revisions when implementing an adapter.

```yaml
profile: mac_replay_first
capture:
  transport: existing_go2_webrtc_adapter
  motion_enabled: false
  preserve_native_stream_rates: true
  still_export_hz: 1
  retain_source_and_receive_time: true
  frame_join_tolerance_ms: 100  # flag unmatched data; never fabricate alignment
  require_calibrated_projection: true
storage:
  metadata: sqlite
  media: local_run_directory
  append_only_observations: true
  cloud_upload_enabled: false
perception:
  reasoning_provider: meta
  base_url: https://api.meta.ai/v1
  reasoning_model: muse-spark-1.3
  segmentation_model: sam-3.1
  credential_env: MODEL_API_KEY
  concurrency: 1
  request_timeout_s: 60
  max_requests_per_episode: 20
  max_output_tokens: 2000
  cache_key: input_hash_model_prompt_schema_version
  validate_evidence_ids: true
mapping:
  frame: per_run_local
  voxel_size_m: 0.05
  cross_run_registration: review_required
  appearance_layer: optional_offline_reconstruction
workflow:
  executor: persisted_local_state_machine
  max_reinspection_attempts: 2
  external_side_effects: operator_approved
  service_submission: idempotent_with_reconciliation
  robot_command_retries: 0
verification:
  policy: task_specific_rules
  require_same_place: true
  require_relevant_coverage: true
  require_post_action_observation: true
  illustrative_access_freshness_s: 300
  uncalibrated_confidence_cannot_close: true
simulation:
  engine: mujoco
  robot_connection_enabled: false
  scenes: [clear_ramp, occluded_cart, removed_cart, wrong_entrance]
  seeds: [11, 23, 47]
```

The freshness value depends on the environment and user's departure time. It must be tuned independently from media retention. Keep credentials outside tracked files. Apply the same observation permissions to derived crops, embeddings, graph queries and exported evidence.

## 8. Replay, simulation and deployment

```mermaid
flowchart LR
  E[Versioned captured episodes] --> R[Replay perception and workflows]
  E --> G[Reviewed geometry and task annotations]
  G --> S[Simulation: collision scene and task variants]
  R --> F[Failure cases and labels]
  S --> F
  F --> C[Candidate prompt, model or policy]
  C --> T[Held-out replay and simulation evaluation]
  T --> D[Shadow decisions beside existing system]
  D --> A[Approved bounded deployment]
  A --> E
```

Replay tests perception and event handling against recorded inputs. Simulation tests counterfactual actions against an explicit environment model. A video reconstruction alone does not supply trustworthy collision geometry, reset states, action semantics or reward. Build those explicitly for each task family.

Start with perception and workflow experiments: frame selection, conflicting reports, delayed uploads and verification. Training becomes useful once a repeatable failure and suitable labels exist. Optimize measured latency, cost and memory after the task succeeds. Split evaluation by episode/place rather than adjacent frames to reduce leakage.

## 9. First implementation slice and acceptance cases

Implement an evidence-linked issue lifecycle on recorded data: `open → assigned → reported_done → awaiting_verification → verified_resolved`. Add `conflicting`, cancellation and expiration paths without deleting the event history.

| Test | Required behavior |
|---|---|
| Inject a false “fixed” report | Schedule reinspection; do not clear the issue. |
| Deliver an old clear frame after a newer blockage | Retain event-time ordering and the blockage evidence. |
| Show an occluded follow-up | Preserve uncertainty and request useful coverage. |
| Restart after submitting a work order | Reconcile receipt without duplicating the order. |
| Match the wrong entrance | Refuse closure; request identity resolution. |
| Replay a run without LiDAR | Expose missing modality; do not generate a synthetic measured cloud. |
| Change a task constraint mid-run | Invalidate affected steps and retain completed, still-valid work. |
| Replay with all network access disabled | Use recorded/stub model results and create no physical or service side effects. |

Measure false-clear rate per verified issue, missed changes per labeled episode, evidence-reference validity, duplicate external actions, time to verified resolution, model cost per completed task, and operator interventions. Report denominators and coverage alongside each result. No result is claimed by this design document.
