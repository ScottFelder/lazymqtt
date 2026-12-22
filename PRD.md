# LazyMQTT — Product Requirements Document

| Document control | Value |
|---|---|
| Document ID | LMQ-PRD |
| Revision | 0.1 — retrospective product baseline |
| Status | Draft for product-owner approval |
| Date | 2026-12-22 |
| Product owner | Scott Felder (repository owner; approval pending) |
| Product baseline | v0.1.5 (tag and master identical at review) |
| Baseline commit | [6ec9838](https://github.com/ScottFelder/lazymqtt/commit/6ec983839be32f0577e75604597c5b901429f302) |
| License | MIT |
| Repository | [ScottFelder/lazymqtt](https://github.com/ScottFelder/lazymqtt) |

## 1. Purpose and authority

This PRD reconstructs the product requirements from the shipped application, its release history, repository documentation, selected source modules and maintainer feedback. It is intended to become the living product contract for LazyMQTT, not a retrospective claim that every requirement was formally specified or tested before release.

Once approved, it defines the product outcomes, supported capabilities, scope boundaries and acceptance criteria against which new features and regressions are evaluated. The implementation remains the authority for observed behavior; discrepancies between the approved requirements and code are tracked as gaps rather than silently rewriting either.

- **Baseline:** capability documented or evidenced in v0.1.5. The acceptance checks below are reconstructed regression expectations, not a test-execution report.
- **Proposed:** candidate future requirement, not committed to any version until approved.
- **Deferred:** intentionally outside the current product baseline; may be reconsidered.
- **Gap:** current behavior or uncertainty that should not be represented as a completed requirement.

Priority for new work: P0 = critical safety, reliability or regression; P1 = high product value; P2 = valuable enhancement; P3 = discovery or optional extension. Proposed priorities and target metrics are recommendations pending approval. Document revisions are independent of application releases.

## 2. Product definition

### 2.1 Problem statement

Engineers integrating MQTT-based systems need to discover topics, observe messages, inspect payloads, reproduce problems and exercise subscribers from environments where desktop GUI clients may be impractical. Basic subscription and publication tools can expose raw messages, but repeated debugging also requires structured payloads, historical context, traffic generation, validation and replay.

LazyMQTT began as a terminal MQTT client for accessing brokers from environments with restrictive network access. Its maintainer subsequently identified the direction as a broader IoT MQTT development and testing tool ([maintainer statement, issue #7](https://github.com/ScottFelder/lazymqtt/issues/7#issuecomment-5259029535)). It does not bypass firewall or broker access controls: normal authorized connectivity is a prerequisite.

### 2.2 Vision

**A fast, terminal-native MQTT development, inspection and testing workbench that makes broker traffic understandable and reproducible, with a lightweight core and opt-in specialized features.**

### 2.3 Product goals

| ID | Outcome |
|---|---|
| G-01 | Connect to authorized development, lab or operational brokers from a terminal with minimal setup. |
| G-02 | Understand topic hierarchy, current state and recent message activity without manually decoding streams. |
| G-03 | Publish controlled test traffic and reproduce conditions using templates, generators and replay. |
| G-04 | Detect malformed, unexpected or absent data using optional structured inspectors, schemas, alerts and analytics. |
| G-05 | Preserve a responsive, discoverable, keyboard-first interface with optional mouse interaction. |
| G-06 | Extend specialized workflows without bloating the core or requiring external runtime infrastructure. |
| G-07 | Maintain predictable behavior and safe handling of broker-side effects, credentials and local data. |

### 2.4 Positioning and scope

LazyMQTT is a client-side developer and diagnostic workbench, not an MQTT broker, a replacement for production observability platforms, a device provisioning system or a general-purpose IoT dashboard. It is useful locally or within SSH-accessible environments where the terminal host can reach the broker. A single process has one active broker connection. Multiple saved profiles and separate application instances are supported; simultaneous connections in one UI are not baseline functionality.

The product should retain standalone value even if it later becomes part of a wider engineering-tool suite. Shared components or integration with SignalPath are exploratory, not prerequisites or commitments. No rename, commercialization, cloud backend, telemetry service, or plugin marketplace is assumed.

### 2.5 Users and jobs to be done

| Persona | Primary job | Success |
|---|---|---|
| IoT/OT integration engineer | Investigate devices, gateways and broker traffic in a terminal-accessible environment | Find a topic, inspect its latest payload and trace recent behavior |
| Software developer | Develop or debug MQTT producers and consumers | Subscribe, send a test message, see the result, repeat |
| QA/test engineer | Reproduce scenarios and detect invalid data | Generate/record/replay traffic and verify schema or alert outcomes |
| SRE/platform engineer | Diagnose broker connectivity or unexpected activity | Open a saved profile, examine activity, identify errors without unintended writes |
| Advanced user/contributor | Extend the tool for domain-specific diagnostics | Add a focused plugin without coupling to UI or connection internals |

These personas are inferred from product usage and the maintainer's direction; they are not validated market research.

## 3. Principal workflows

1. **Connect and inspect:** create/select profile → connect → automatically subscribe → expand topic hierarchy → inspect current payload and recent history → copy useful data.
2. **Interactive test:** choose topic → open publish form → enter payload, QoS and retain setting → review/send → observe broker traffic.
3. **Validate and monitor:** enable relevant plugins → configure topic-specific mappings/rules → connect → observe annotations, errors and traffic summaries.
4. **Reproduce:** enable recorder → capture messages → stop capture → choose/edit recording → select replay options → replay to broker with the default topic prefix → observe results.
5. **End session safely:** stop active test activity as appropriate → initiate disconnect → confirm or cancel → return to saved profiles.

Success means the user can perform these workflows without external scripts for the supported features; the broker, terminal, network and credentials remain external prerequisites.

## 4. Shipped functional requirements

Unless stated otherwise, all requirements in this section have status **Baseline, v0.1.5**. IDs remain stable when requirements evolve. The version column records first release or material enhancement where the changelog identifies it; it is not a statement that every sub-behavior first appeared in that version.

### 4.1 Connection management and MQTT communication

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| CON-01 | Create, view, edit and delete named broker profiles with host, port, client ID, credentials and TLS settings. | Save two profiles, restart, edit one and delete the other; remaining profile persists. | 0.1.0 |
| CON-02 | Persist a per-profile list of topic filters and QoS 0/1/2; support MQTT wildcards. | Add/edit/delete filters with distinct QoS; restart and verify the selections are restored. | 0.1.3 enhancement |
| CON-03 | Connect from a saved profile and subscribe to configured filters; show connection lifecycle/errors. | Connect to an authorized broker, publish to matching/nonmatching filters, observe expected messages and status. | 0.1.0 |
| CON-04 | Support username/password and optional TLS; verify server certificates by default and permit explicit opt-out. | Verified TLS accepts trusted server and rejects untrusted certificate; explicit opt-out permits the intended lab connection. | 0.1.1 enhancement |
| CON-05 | Assign a unique runtime client ID derived from the configured prefix and maintain at most one active connection per process. | Two instances using the same profile can connect without client-ID takeover; switching sessions closes the old handle. | 0.1.5 baseline |
| CON-06 | Permit live subscribe and unsubscribe; store subscription changes with the profile. | Add a filter at QoS 1, receive a matching message, unsubscribe and verify it is no longer persisted. Overlapping filters may still deliver that topic. | 0.1.3 enhancement |
| CON-07 | Support recovery from broker/network interruption and intentional disconnection without unintended reconnect. | Interrupt and restore broker, observe recovery attempt; explicit disconnect stops the old connection. See GAP-06 for subscription recovery nuance. | 0.1.5 baseline |
| CON-08 | Require confirmation before disconnecting via broker Escape or command menu. | Cancel keeps session/tree/history; confirm returns to profiles and clears session state. Escape first cancels an active text selection. | 0.1.5 |

### 4.2 Topic browsing, payload inspection and history

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| OBS-01 | Aggregate received messages into a collapsible slash-delimited topic hierarchy with per-topic count and last-value preview. | Publish to sibling and nested topics; verify their placement, counts and latest values. Parent-only rows need not have an independent last value. | 0.1.0 |
| OBS-02 | Expand/collapse individual branches and entire selected subtrees without losing selected branch. | Expand then collapse a nested subtree using E/C; neighboring branches remain unchanged. | 0.1.2 enhancement |
| OBS-03 | Show the selected topic's latest payload and recent per-topic history with timestamp, QoS and retained flag; expand history entries. | Send multiple messages with distinct metadata; select topic and expand entries to inspect contents. | 0.1.0; QoS labels 0.1.3 |
| OBS-04 | Maintain bounded in-memory recent history; preserve stable message identity for history expansion and plugin annotations. | Cross 5,000 total session-history messages; oldest 1,000 are evicted per trim and corresponding old annotations removed. Latest values in the tree may outlive history entries. | 0.1.5 baseline |
| OBS-05 | Focus Topics, Payload and History independently; collapse/restore either message pane to allocate viewing space. | Switch focus using Tab or 1/2/3; fold and restore the message pane with z. | 0.1.0 |
| OBS-06 | Support keyboard text selection and clipboard copy; paste into input fields. | Select text in Payload/History and yank; paste into an input without decorative UI text. | 0.1.0 |
| OBS-07 | Clear local selected topic/subtree or tree independently of broker subscriptions and retained data. | Clear a subtree, verify it disappears locally and reappears after new traffic; no broker retained deletion occurs. | 0.1.5 baseline |
| OBS-08 | Preserve exact received payload bytes for binary inspection, while providing a text rendering for raw display. | Receive a non-UTF-8 protobuf payload; decoder receives original bytes and raw text mode remains available. This does not imply byte-exact binary publishing or recording. | 0.1.4 |
| OBS-09 | Auto-select an applicable structured view if enabled; make raw/structured preference sticky and skip inapplicable views. | Navigate among JSON, XML, protobuf and plain text; toggle raw, change messages, verify raw stays selected until changed. | 0.1.4 |

The v0.1.5 history implementation retains roughly 4,001–5,000 messages globally between trim cycles after reaching the limit, not an unlimited persistent per-topic archive. The topic tree and event queues have separate resource behavior.

### 4.3 Publish and broker actions

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| PUB-01 | Provide interactive publication to a topic with a text payload, QoS 0/1/2 and optional retain. | Publish with each QoS and with/without retain; an independent authorized subscriber observes broker behavior. | 0.1.0 |
| PUB-02 | Allow clearing a broker's retained message on the selected topic only after explicit confirmation. | Set a retained message on a disposable broker/topic, cancel clear and verify it remains; confirm and verify a new subscriber no longer receives it. | 0.1.0 |
| PUB-03 | Report connection and command errors surfaced by the MQTT client. | Exercise invalid credentials, lost connectivity or rejected client commands; inspect visible status. The current UI does not guarantee end-to-end device processing or broker acknowledgement visibility. | 0.1.5 baseline |

### 4.4 Interaction, accessibility and customization

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| UX-01 | Provide keyboard-first navigation, command shortcuts, a discoverable command menu and contextual help. | Complete connection, inspection, publish and disconnect with keyboard only. | 0.1.0 |
| UX-02 | Support menu accelerator keys, nested plugin commands and adjustable plugin options. | Invoke a core shortcut via menu, open plugin submenu, cycle an option without closing it. | 0.1.2 enhancement |
| UX-03 | Show core help and one help tab per enabled plugin; update plugin-specific hints dynamically. | Enable/disable a plugin and verify help/hints reflect state; open contextual help from its submenu. | 0.1.2–0.1.3 |
| UX-04 | Provide Default, Dracula, Nord, Gruvbox Dark and Solarized Dark presets and editable color roles with immediate preview and persistence. | Apply preset, edit one role using a named/hex color, restart and confirm chosen theme. | 0.1.0 |
| UX-05 | Allow mouse selection, double-click and wheel navigation in the connection list and topic pane. | Click a profile, double-click to connect; click topic, double-click branch, scroll topic pane. | 0.1.5 |
| UX-06 | Allow pointer-based focus, cursor placement, text drag-copy, history expansion and pane-local scrolling. | Drag across text then paste clipboard contents; wheel over History without moving Topics; double-click history entry. | 0.1.5 |

Mouse support supplements rather than replaces keyboard workflows. Native terminal text selection depends on the terminal's modifier behavior (e.g. Shift/Option).

### 4.5 Plugin platform

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| PLG-01 | Ship plugins compiled into the application; make each opt-in and persist enabled state. | Fresh config has plugins disabled; enable one, restart and verify state and functionality. | 0.1.0 |
| PLG-02 | Allow enabled plugins to observe lifecycle, incoming messages and ticks, and request supported actions through the host. | An enabled observer receives traffic and can annotate; disabled observer does not handle new events. | 0.1.0 |
| PLG-03 | Allow plugins to supply alternate inspectors, commands, options, contextual help and dashboard panes without direct UI/connection manipulation. | Exercise structured inspection, command invocation and analytics pane; core remains usable with all plugins disabled. | 0.1.0–0.1.4 |
| PLG-04 | Preserve plugin configurations with appropriate global or per-connection scope. | Configure distinct broker alert/schema/proto mappings and reconnect; verify no cross-profile mix-up. Global presets/generators remain shared. | 0.1.5 baseline |

### 4.6 Bundled plugin catalog

The following ten plugins are bundled in v0.1.5. No plugin is required for core browsing or publishing.

| ID | Plugin / version introduced | Product requirement and acceptance check |
|---|---|---|
| EXT-01 | json-marker / 0.1.0 | Annotate JSON validity; valid and invalid text produce distinguishable results. |
| EXT-02 | json-view / 0.1.0 | Pretty-print and syntax-color JSON in an alternate inspector; invalid JSON falls back to an applicable/raw view. |
| EXT-03 | xml-view / 0.1.4 | Pretty-print and syntax-color supported XML; non-XML should not select the XML inspector. |
| EXT-04 | protobuf-view / 0.1.4 | Map topic filters to a .proto definition and message type per connection; compile without external protoc and display decoded named fields. A known-good binary fixture decodes; invalid mapping or undecodable payload produces an error or raw fallback. |
| EXT-05 | topic-alerts / 0.1.0 | Configure per-connection above/below, changed and silent rules; optionally extract numbers/numeric strings from dot-path JSON fields, including arrays; show warning/error annotation or status. Trigger rules with known test inputs and verify no external command executes. |
| EXT-06 | json-schema / 0.1.0 | Configure per-connection topic-filter/schema pairs; validate against first matching mapping and report failures with path. Validate examples for supported constraints; explicitly document unsupported keywords. |
| EXT-07 | publish-templates / 0.1.0 | Persist global topic/payload/QoS/retain presets, expose via menu, prefill publish form and allow placeholder editing/review before send. Save current form as a named template and reuse after restart. |
| EXT-08 | payload-generator / 0.1.0 | Generate counter, random or timestamp payloads, optionally in JSON templates; support one-shot and interval-based streaming toggles. Verify one-shot count and start/stop streaming on a disposable topic. |
| EXT-09 | traffic-analytics / 0.1.0 | Show live rate, peak, total, throughput, QoS distribution, retained share and busiest topics; reset on connection lifecycle. Feed known messages, inspect consistent aggregates and reset on next session. |
| EXT-10 | topic-recorder / 0.1.0 | Record per-connection traffic to editable JSONL with relative timing; replay selected/latest recording, optionally loop or select 1x/2x/5x speed. Default prefix replay/ is applied and recording pauses during replay. Verify listing, editing with validation, save-as, rename/delete and replay of timed text fixtures without capture feedback. |

JSON Schema support is a subset (type, required, properties, items, enum, const, numeric boundaries, string lengths and array lengths). Unsupported keywords are ignored by current code; it must not be marketed as full specification compliance. Recorded payloads and outgoing publishes are text, even though received binary bytes are preserved for inspection.

### 4.7 Persistence, packaging and distribution

| ID | Requirement | Regression acceptance check | Version |
|---|---|---|---|
| SYS-01 | Store configuration locally under XDG_CONFIG_HOME/lazymqtt or ~/.config/lazymqtt; migrate the former macOS application-support path once. | Start with test config directory; verify profile, theme and plugin persistence, then exercise legacy migration in isolated home. | 0.1.0 |
| SYS-02 | Ship a standalone executable with help/version options under the MIT license. | Run --help and --version; report version matches release manifest. | 0.1.0 |
| SYS-03 | Document supported binary targets and install through GitHub releases, Cargo and the Homebrew tap. | Release workflow produces macOS arm64/x86-64 and Linux x86-64 tarballs, crate publication and matching Homebrew formula. Verify installed binary/version for supported paths. | 0.1.0+ |
| SYS-04 | Keep on-disk state separated by purpose and use stable connection IDs for connection-owned plugin data. | Rename a profile and confirm per-profile settings/recordings resolve by ID. | 0.1.5 baseline |

Published target matrix is macOS Apple Silicon and Intel, and Linux x86-64. Other platforms (including Windows and Linux ARM binary releases) are not verified commitments. Cargo source installation may work elsewhere but is not a guarantee of platform support. The manifest declares Rust 1.74; dependency compatibility and the actual minimum supported Rust version require verification.

## 5. Quality attributes and constraints

These requirements describe the product-level quality contract. Where no measured baseline exists, proposed thresholds must be approved and benchmarked, not advertised as achieved.

| ID | Quality attribute | Baseline / proposed acceptance |
|---|---|---|
| NFR-01 | Responsiveness | Baseline intent: terminal interaction does not wait on network I/O. Proposed: p95 key-to-visible-response <=100 ms at 100 messages/s with 1 KiB payloads, 1,000 topics, over 10 min on a recorded reference machine. |
| NFR-02 | Throughput and resource use | Baseline: asynchronous MQTT task; 5,000-message global history threshold with batch eviction; max MQTT packet size configured at 10 MiB each direction. Proposed: under a defined burst, UI remains operable and memory/queue growth is bounded with explicit loss/eviction reporting if needed. |
| NFR-03 | Reliability | Baseline: automatic reconnect attempts on transient errors and explicit disconnect stops old polling. Proposed: demonstrate no leaked connection or stale test generator after 100 connect/disconnect cycles; resolve GAP-06 before making stronger recovery claims. |
| NFR-04 | Data fidelity | Baseline: topic, received bytes, text view, QoS, retained flag and local timestamp available to core/inspectors as applicable. Proposed: exact-byte preservation for supported binary publishing and recording/replay, with format compatibility tests. |
| NFR-05 | Security | Baseline: TLS server verification on by default when TLS enabled; explicit verification bypass and plaintext credential storage are limitations. Proposed: OS credential storage, trusted private CA configuration and conspicuous insecure-connection indication. |
| NFR-06 | Usability | Baseline: keyboard-first operation, help, themes and mouse support. Proposed: no essential workflow requires a mouse; visible focus, no color-only critical states, and readable error messages in supported themes. |
| NFR-07 | Portability | Baseline: documented macOS/Linux binary targets and local filesystem state. Proposed: smoke-test each released architecture, clipboard/input behavior and representative remote terminals. |
| NFR-08 | Extensibility | Baseline: in-process host with explicit event/action boundary and opt-in plugins. Do not add a heavyweight external runtime without an approved decision and measured impact. |
| NFR-09 | Maintainability | Baseline repository rules: cohesive modules, separate render/input/state/network concerns, branch per change, scoped technical-debt refactoring, tests for changed behavior. |
| NFR-10 | Privacy and operational safety | Product must make network-write operations distinguishable from local actions. Proposed: no default outbound telemetry, visible recording/replay/generator state, configurable read-only mode and safeguards on unprefixed or retained replay. |

Benchmark protocol (proposed): record hardware, OS, terminal, release build, broker location, payload size, topic count, QoS, plugins enabled, traffic pattern, duration, p50/p95 input latency, CPU, peak/steady-state memory, message accounting and disconnect behavior. Use an isolated local broker and deterministic workload; compare core-only against selected plugins. Define burst envelopes and memory thresholds after collecting baseline results. CI should run deterministic regression checks; avoid brittle workstation-specific timing gates until a repeatable benchmark exists.

## 6. Data lifecycle and operational boundaries

| Data | Current location/scope | Expected behavior / caveat |
|---|---|---|
| Connection profiles | connections.json; local global list | Credentials are currently plaintext. Treat as sensitive. |
| Topics, history, annotations | In memory, active session | Clear on intentional disconnect; history eviction is global. Not archival storage. |
| Theme and plugin enablement | theme.json, plugins/config.json | Persist across restarts. |
| Alerts, schemas, protobuf mappings | Under plugins/, per connection ID | Loaded for relevant connection; edits scoped to profile. |
| Publish templates and generators | Under plugins/, global | Shared across profiles; review destination before sending. |
| Recordings | plugins/recordings/, per connection ID, JSONL | May contain sensitive payloads; relative timing and text payloads, not a complete MQTT packet capture. Deletion is file deletion, not secure erasure. |

Broker permissions, availability, delivery behavior and subscriber processing remain external dependencies. Clearing a retained message modifies broker state. Local clear commands do not. Replay prefixes reduce accidental interference but do not make replay inherently safe: a subscriber can still match the prefixed topic, and the prefix may be disabled. Use disposable brokers or deliberately authorized test topics for verification.

## 7. Release reconstruction

Dates are the dates recorded in CHANGELOG.md; tags and commit timestamps may use a different timezone.

| Release | Date | Product increments |
|---|---|---|
| 0.1.0 | 2026-07-28 | Core connection/topic/inspector/publish workflows, eight initial plugins, command menu, theme, XDG config, help/version |
| 0.1.1 | 2026-07-30 | Explicit TLS certificate verification toggle (issue #2) |
| 0.1.2 | 2026-08-01 | Command accelerators, plugin status hints, subtree expansion/collapse |
| 0.1.3 | 2026-08-04 | Tabbed/plugin contextual help, explicit QoS labels, managed subscriptions with per-filter QoS |
| 0.1.4 | 2026-08-12 | XML and protobuf inspectors, exact inbound bytes, automatic/sticky applicable payload views |
| 0.1.5 | 2026-10-21 | Mouse interaction in core screens and confirmed disconnect |

Source: [CHANGELOG.md](CHANGELOG.md), [release tags](https://github.com/ScottFelder/lazymqtt/tags). Release v0.1.5 and master compared identical at the baseline commit. Release workflow configuration was inspected; actual distribution artifacts and registry availability were not independently exercised.

## 8. Known gaps and product risks

These findings are not new feature commitments. They distinguish source-observed limitations from requirements to verify.

| ID | Finding | Impact / next action |
|---|---|---|
| GAP-01 | Passwords are stored as plaintext JSON (AGENTS.md; config.rs). | Credential exposure on shared systems/backups. Prioritize OS keyring migration with explicit fallback decision. |
| GAP-02 | TLS verification can be disabled; no private CA/client-certificate fields in the current connection model. | Unverified peers can impersonate broker; add trusted private CA support and assess mTLS. Keep secure default. |
| GAP-03 | Incoming bytes are preserved but publish/recording models use strings. | Binary data can be corrupted by text conversion; do not claim byte-exact replay. |
| GAP-04 | Bounded history does not bound tree cardinality, payload bytes or unbounded event/command channels; plugin callbacks and file I/O may compete with UI work. | High-rate/high-cardinality traffic can cause memory or latency pressure. Measure first; introduce explicit budgets/backpressure semantics. |
| GAP-05 | Schema validator ignores unsupported keywords. | Potential false assurance; document subset and report unsupported constraints or evaluate full validation. |
| GAP-06 | MQTT task snapshots subscriptions at connect and uses that snapshot on subsequent ConnAck, while live edits occur separately. | Reconnect may restore stale subscriptions. Verify with broker restart and reconcile desired subscriptions; validate SUBACK/error semantics. |
| GAP-07 | README feature summary/keybinding table lags managed subscription QoS and some newer controls; FEATURES.md is referenced but was not found at baseline. | Confusing onboarding and roadmap references. Reconcile docs with code/PRD rather than infer missing roadmap. |
| GAP-08 | Config load may silently return defaults on parse/read failure; simple write can replace file non-atomically. Recording reader skips invalid lines. | Silent state loss or partial playback. Design validation, recovery and atomic persistence. |
| GAP-09 | No demonstrated quantitative performance, full platform or protocol conformance baseline. | Do not equate configured packet size with measured capacity, or rumqttc use with MQTT 5 feature support. |
| GAP-10 | Publishing, generator and replay can affect live devices; default prefix is not isolation. | Add explicit operational safeguards and visible action state. |
| GAP-11 | AGENTS.md mentions historic lint warnings, while CONTRIBUTING.md and CI require zero warnings. | CI configuration is the actual gate; verify current clean status rather than grandfather warnings. |

## 9. Forward product roadmap (proposed, not scheduled)

The roadmap is organized by outcome, not release number. Backlog source is identified so maintainer/user requests are distinguishable from recommendations. Product owner approves scope and sequence before implementation.

| ID | Priority | Candidate capability | Acceptance intent / origin |
|---|---|---|---|
| FTR-01 | P1 | Configurable topic activity indication | [Open issue #11](https://github.com/ScottFelder/lazymqtt/issues/11); opt-in/out, selectable topic/subtree scope, bounded indication under sustained high rates; preserve focus and no per-message flicker storm. Use theme roles and non-color cue where feasible. |
| FTR-02 | P0 | Safe credentials and TLS trust | GAP-01/02; migrate credentials to OS keyring without losing profiles; trusted private CA support; warn on bypass; avoid logging secrets. Evaluate mTLS separately. |
| FTR-03 | P0 | Resource budgets and reliable session recovery | GAP-04/06; benchmark, define capacity and overflow behavior, reconcile subscriptions after reconnect and ensure old session tasks terminate. |
| FTR-04 | P1 | Search, filtering and topic pinning | Proposed; find a topic by substring/filter, filter visibility without unsubscribing, preserve selection and demonstrate usability over large trees. |
| FTR-05 | P1 | Binary-safe payload workflows | GAP-03; hex/byte inspection, file/hex publish where approved, versioned recording format retaining exact bytes, legacy text recording compatibility and byte-equality replay tests. |
| FTR-06 | P1 | Safer test and replay controls | GAP-10; profile-level read-only option, review target/QoS/retain and estimated replay volume; explicit confirmation for risky unprefixed/retained replay, clear stop/status and no background sends after stop. |
| FTR-07 | P1 | Robust local persistence | GAP-08; atomic save, schema/version validation, recovery and actionable errors; malformed recordings do not silently replay without user awareness. |
| FTR-08 | P2 | Expanded validation and transformation | GAP-05 plus AGENTS.md's deferred mechanisms and README roadmap reference; clarify schema coverage, investigate schema-aware transformations and additional domain decoders while preserving raw bytes. |
| FTR-09 | P2 | Capture export and richer traffic analysis | Proposed; export a scoped session with metadata; support time range/filter comparison and distinguish received events from retained snapshots; document sensitive data handling. |
| FTR-10 | P2 | Configuration portability and release hardening | Proposed; export/import profiles without credentials by default; pin/test supported targets and actual Rust MSRV; verify installation channels and migration compatibility. |
| FTR-11 | P2 | MQTT capability expansion | Proposed discovery; establish supported protocol/version matrix; assess MQTT 5 properties, session controls, WebSockets and acknowledgements by user need, not presumed support. |
| FTR-12 | P3 | Multiple active broker workflows | Proposed discovery; assess tabs/sessions and comparison, visibility of active target and independent state. Do not weaken one-session safety without clear UX. |
| FTR-13 | P3 | External plugin model / engineering-tool integration | AGENTS.md defers external-process/WASM plugins and command palette; explore stable event interface and shared components with SignalPath if strategically useful. Require an architecture decision for isolation, permission controls, API versioning and performance. |
| FTR-14 | P1 | Documentation alignment and baseline verification | GAP-07/09/11; update README and stale FEATURES.md references, reconcile contribution guidance, smoke-test shipped baseline and label verified coverage. |

Recommended sequence: establish baseline verification and tackle trust, lifecycle and resource gaps first; deliver visible developer value through FTR-01 and FTR-04; then expand safe binary and testing workflows. External plugin loading and broader suite integration should not precede a stable core contract.

### 9.1 Proposed elaboration — FTR-01

**User story:** As an engineer monitoring a selected set of topics, I want to distinguish newly active topics without scanning payload values or losing focus.

Acceptance proposal:
- With indication disabled, the existing topic renderer behaves unchanged.
- With indication enabled, an eligible topic changes its visual activity state on reception and returns to idle after a defined interval.
- User can choose global indication or selected topic/subtree scope (exact selection UX and default pending review).
- On repeated messages, indication is coalesced rather than animated per packet; message counts continue representing received messages.
- Collapsed branches have a clear, agreed aggregation rule; unrelated branches do not become active.
- Indication remains distinguishable from selection and alert severity across themes; keyboard navigation remains responsive.
- Tests cover expiration, repeated reception, scope, nested topics, reconnect/reset and high-volume workloads.

Open decisions: default off vs on; duration; parent propagation semantics; persistent rule scope; theme role and accessibility behavior. Do not implement before approval of the issue's refined criteria.

## 10. Explicit non-goals for baseline

- Running a broker, administering broker ACLs, managing device fleets or storing enterprise telemetry indefinitely.
- Guaranteed delivery to or acknowledgement by downstream devices from a publish action.
- Full MQTT 5 conformance, custom transport support or multi-broker UI.
- Full JSON Schema specification support and lossless binary record/replay.
- External runtime plugins, cloud synchronization, hosted service or team accounts.
- Replacing existing independent tooling or merging with SignalPath.
- Committing a cost, revenue, adoption target or release deadline without product-owner approval.

## 11. Success measures and verification

Measurements are proposed, not historical results.

| Measure | Definition | Initial success criterion |
|---|---|---|
| Core workflow completion | Clean install → connect → inspect → publish test message → disconnect | Pass on every supported binary target using isolated test broker. |
| Requirements coverage | Baseline IDs mapped to reproducible test cases or manual verification records | 100% disposition (pass/fail/not tested with owner), not a claim of 100% pass. |
| Responsiveness | p95 key-to-visible latency using NFR-01 workload | <=100 ms proposed; establish baseline before release gate. |
| Session reliability | Repeated reconnect and disconnect scenario | No stale session or unintended publications in defined scenario; 100 cycles proposed. |
| Replay fidelity | Compare recorded against subscriber-observed text payload, topic rewrite, QoS/retain intent and timing | Exact supported text data match, timing tolerance documented; binary fidelity tracked separately. |
| Plugin safety | All disabled/enabled-state, invalid data and scoped config checks | Disabled plugin does not introduce new active effects; malformed payload does not terminate session. |
| Distribution integrity | Installed version and expected released architecture; checksums for Homebrew | Every supported target passes a launch/version and broker smoke test. |
| Feedback | Open issues and regressions periodically triaged | Every accepted feature has an ID, scope, criteria and disposition before implementation. |

Verification strategy:
- Unit tests: topic tree, topic filters, config round-trips, selection math, plugin event/annotation behavior, validators and recording parsing.
- Integration tests: authorized local MQTT broker, publish/subscribe, QoS and retain, TLS success/failure, reconnect, profile isolation, binary fixtures.
- UI regression: keyboard and mouse, viewport/folding, help, theme/contrast, clipboard, confirmation cancellation.
- Release smoke and performance benchmark as described above.

No tests were executed for this retrospective PRD. Existing test source and CI configuration are evidence of intended checks, not evidence of passing results.

## 12. Product change governance

The PRD answers **what and why**. Technical designs, implementation plans and architecture decisions answer **how**. GitHub issues hold the granular delivery backlog; CHANGELOG.md records what was released; AGENTS.md and CONTRIBUTING.md govern engineering behavior. Do not turn the PRD into a running list of commits or duplicate every task.

### 12.1 Lifecycle

1. **Propose:** open a GitHub issue with problem, persona, outcome, affected requirement IDs, scope, non-goals, proposed acceptance and implications.
2. **Triage:** product owner assigns priority, rejects, defers or approves candidate scope; new requirements receive stable IDs.
3. **Design:** for nontrivial architecture/interface, dependency, persistence or security changes, document an ADR or technical design and link it to issue/requirement.
4. **Implement:** dedicated branch from master, scoped refactoring as required, code/tests/docs together; no direct feature commits to master.
5. **Review:** PR links issue and requirement IDs, lists acceptance evidence, identifies compatibility/risk, updates PRD when product behavior changes and CHANGELOG.md Unreleased for user-visible changes.
6. **Release:** CI gate plus applicable smoke/acceptance evidence; maintainer follows RELEASING.md. Update requirement status/first release and baseline revision when scope changes.
7. **Maintain:** defects link to existing IDs; retain stable IDs and mark superseded/deprecated behavior rather than recycling identifiers.

An accepted requirement is not "shipped" until code, acceptance evidence and release are linked. A bug fix that restores the contract need not create a new functional requirement. A change that alters the contract must update the PRD.

### 12.2 Feature issue template (recommended)

    Title:
    Requirement ID(s):
    Status / priority / target release (or TBD):
    User / problem:
    Desired outcome:
    Scope:
    Out of scope:
    Acceptance criteria (Given / When / Then):
    Security, broker side effects and data implications:
    Compatibility / migration:
    Technical design or ADR (if needed):
    Verification plan:
    Dependencies / open questions:
    Product owner decision / date:

### 12.3 Definition of done

- Approved issue and traceable requirement (or explicitly documented defect).
- Acceptance criteria satisfied with recorded evidence; gaps documented.
- Formats, clippy with warnings denied, tests and required CI checks pass.
- Regression tests cover failure/edge conditions, data isolation and cancellation relevant to the feature.
- User-facing help, README, changelog and PRD updated as applicable.
- Architecture boundaries and product constraints maintained; scoped refactoring reviewed.
- Reviewed PR merged to master; release/version recorded when shipped.

### 12.4 PRD revision history

| Revision | Date | Change | Approval |
|---|---|---|---|
| 0.1 | 2026-12-22 | Retrospective v0.1.5 baseline, requirement IDs, known gaps, proposed roadmap and governance | Pending |

## 13. Decisions required before approval

1. Approve the product vision: standalone terminal MQTT development and testing workbench, broader than basic inspection.
2. Confirm persona priorities, open-issue priority and whether FTR-01 is the next user-facing feature.
3. Confirm security and resource/reconnect hardening sequence and approve measurable quality targets after benchmarking.
4. Decide whether Windows/Linux ARM, MQTT 5, mTLS, and multi-broker support are near-term priorities or deferred.
5. Confirm that the PRD is the source of truth for product scope and GitHub issues the delivery backlog; approve governance conventions and stable ID scheme.
6. Decide if and when broader suite integration/naming should become a separate product decision.

## 14. Evidence and limitations

Reviewed 2026-12-22:

- [README.md](https://github.com/ScottFelder/lazymqtt/blob/6ec983839be32f0577e75604597c5b901429f302/README.md): user workflows, plugins, installation, configuration.
- [CHANGELOG.md](https://github.com/ScottFelder/lazymqtt/blob/6ec983839be32f0577e75604597c5b901429f302/CHANGELOG.md): release evolution.
- [Cargo.toml](https://github.com/ScottFelder/lazymqtt/blob/6ec983839be32f0577e75604597c5b901429f302/Cargo.toml), [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [RELEASING.md](RELEASING.md): constraints and workflow.
- [src/config.rs](src/config.rs), [src/mqtt.rs](src/mqtt.rs), [src/tree.rs](src/tree.rs), [src/app/connection.rs](src/app/connection.rs), [src/app/broker.rs](src/app/broker.rs), [src/app/screen.rs](src/app/screen.rs): current selected implementation behaviors.
- [src/plugin/mod.rs](src/plugin/mod.rs), [src/plugin/builtin/mod.rs](src/plugin/builtin/mod.rs), [src/plugin/recordings.rs](src/plugin/recordings.rs), [src/plugin/builtin/recorder.rs](src/plugin/builtin/recorder.rs): plugin host, catalog and recorder model.
- [CI workflow](.github/workflows/ci.yml), [release workflow](.github/workflows/release.yml): build/test and distribution intent.
- [Issue #2](https://github.com/ScottFelder/lazymqtt/issues/2): certificate verification concern, closed completed.
- [Issue #7](https://github.com/ScottFelder/lazymqtt/issues/7): maintainer product direction; closed not planned as a collaboration proposal.
- [Issue #11](https://github.com/ScottFelder/lazymqtt/issues/11): open activity indicator request and maintainer's scope/rate concern.

This is a selected source and release-history review, not a comprehensive code audit, running application, test report, distribution verification, market analysis or approved roadmap. The missing FEATURES.md was not reconstructed as historical fact. Future ideas and numerical targets were proposed for review, not attributed to historical user commitments.
