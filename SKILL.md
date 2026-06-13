---
name: feature-spec
description: Turn a built or described backend feature into one structured feature-spec.md that any downstream tool or teammate can consume. Use when a developer wants to document or hand off what they built or are building — phrases like "create a feature spec", "document this for the frontend", "write a handoff for this API", "what does the frontend need to know about this change", "generate a spec from this PR/diff/schema", or "capture this feature". Reads a repo directly (diff, route files, schema, OpenAPI) when available, or works from pasted code or a plain description when not. Produces a single versioned spec at docs/specs/[feature].md covering intent, persona, screens, API surface, data changes, auth, events, and frontend impact. This spec is the shared input contract consumed by the wireframe-preview skill and other tools — produce it here, consume it elsewhere. Do NOT use this to build UI or write application code; it only produces the spec document.
---

# Feature Spec

Capture one backend feature — built or planned — as a single `feature-spec.md` that someone who has never read the backend code can act on, and that other skills can consume mechanically. The spec is the shared contract; this skill is its producer. The wireframe-preview skill and future tools (QA state-mapping, docs) are consumers.

The value is not regenerated API docs — Swagger already does that. The value is the **interpretation layer**: connecting "there's now a `refund_reason` column and a `POST /refunds` endpoint" to "the refund form needs a reason input, the order view should display it, and non-admins get a 403." Extract the mechanical facts, then reason about what they *mean* for whoever consumes the feature.

## What this is NOT

- Not a UI builder and not a code generator. The only output is the spec document.
- Not a verbatim dump of the schema or OpenAPI file. Read those, then synthesize — a reader shouldn't need the source files open to understand the feature.
- Not a guesser-in-disguise. Inferred things (intent, persona, likely screens) are fine and expected, but anything you couldn't determine goes in **Assumptions / open questions**, never stated as fact.

## Workflow

### Fast path: when the feature carries no product weight

Before running the full workflow, judge whether the feature actually *needs* it. Some changes are mechanically real but product-trivial — a plain CRUD endpoint with obvious validation, no new persona, no new screen, no permission rule, no side-effect. For those, the full extract-infer-interpret pass is wasted motion.

When the change adds **no product-layer meaning** (no new screen or state, no new persona, no permission gate, no side-effect a UI must reflect), take the fast path: write a minimal spec with just **Intent** (one line — never skip this, it's the seam every consumer needs) and the **API surface** (endpoint + example request/response), and leave the rest blank. A downstream skill or reader infers the rest.

Our flavor of the shortcut differs from a pure "skip docs for CRUD" rule in one way: **Intent is never dropped.** Even a trivial endpoint gets its one-line "what this lets someone do," because the wireframe skill and other consumers key off it. The shortcut trims the *interpretation* work, not the *contract*.

If you're unsure whether something carries product weight, it does — run the full workflow. The fast path is for the genuinely obvious.

### 1. Find the input (repo if available, else pasted, else ask)

Determine what you have to work with, in this order — never block, degrade gracefully:

- **Repo mode** (you have filesystem/repo access): look for the concrete change. Prefer, in order: a git diff or PR range the user names (`git diff main...HEAD`, a branch, a PR); named source files (route/controller/handler files, serializers, models); a schema or migration file; an OpenAPI/Swagger doc. If the user didn't point at anything specific, ask which feature/branch/files — don't scan the whole repo blindly.
- **Pasted mode** (no repo access, or a cross-repo handoff): the user pastes endpoint definitions, a schema snippet, an OpenAPI fragment, or just describes what they built. Read whatever they give.
- **Description-only mode** (nothing technical yet — e.g. planning a feature before building): work from the plain description. The technical sections will be sparse or intended-behavior only; that's valid.

Detect the mode from what's present. If genuinely nothing is available, ask one question: "Point me at the change — a branch, a PR, the files you touched, or just paste the endpoints / describe the feature."

### 2. Extract the mechanical facts

From whatever input you have, pull the **verifiable** pieces. Read the actual code/schema — don't assume framework conventions without checking:

- **API surface** — each endpoint: method, path, purpose, request fields (name, type, required/optional), response shape, status/error cases. Get types from the real serializer/schema/validation, not from guessing.
- **Field / data changes** — new or changed columns, fields, enums, defaults. From migrations or model diffs. Mark new vs. modified.
- **Auth / permissions** — role checks, scopes, ownership guards, which endpoints 403 for whom. Often in middleware, decorators, or policy files — look for them.
- **Events / side-effects** — emails, notifications, webhooks, jobs enqueued, denormalized fields updated. These drive UI the schema alone won't reveal.

Anything you can read directly is a fact. Anything you're reading *between the lines* (a field named `is_deleted` implying soft-delete UI) is an inference — note it as such.

### 3. Infer the product layer — reason as a PM would

This is where you think in the shoes of a PM/EM, from the evidence. The backend code implies a product story; surface it:

- **Intent** — what does this feature let someone do, in one or two plain sentences? Infer from endpoint names, the data being created/changed, the side-effects. (`POST /refunds` writing a `refund_reason` and emailing the customer → "lets an admin issue a refund with a reason; the customer is notified.")
- **Persona** — who uses it? Infer from auth (an admin-only endpoint → admin persona) and from who the side-effects target (a customer email → customer is a secondary persona).
- **Screens & states (proposed)** — a first cut at the surfaces this feature needs and the states that matter (default, empty, loading, error, permission-denied). Propose generously; this section is explicitly a starting point a consumer (the wireframe skill) or a human will prune. Tie screens to the endpoints where you can ("Refund form → POST /refunds").
- **Frontend impact — the "so what"** — the highest-value section. In consumer terms, what must the front-end now build, change, or handle? New field to render, new error state for the 422, new endpoint to call, permission-gated button. This is the interpretation that makes the spec worth more than raw API docs.
  - *Optional integration hints* — where the code clearly implies it, add brief frontend-handling notes: whether optimistic UI is safe (usually not when a permission or business-rule check can fail server-side), whether a list response is paginated (so the UI needs paging), whether anything is real-time (websocket/polling) versus needing a manual refresh, and any obvious caching consideration. Keep these short and **only when the evidence supports them** — prefix each with "likely" or fold it into Assumptions if you're inferring rather than reading it. Don't pad this with generic frontend advice; a hint with no basis in the code is noise.

Keep inference grounded in the evidence and flag the shakier leaps in Assumptions. If the input was description-only, this layer is mostly the user's own words structured — don't over-invent technical detail that isn't there.

### 4. Write the versioned spec

Copy `assets/feature-spec.template.md` and fill the sections you have. Write to **`docs/specs/<feature-slug>.md`** — versioned per feature, since a project accumulates many specs (unlike a single-file config). Pick a clear slug from the feature (`refund-flow`, `invite-teammates`).

Rules for filling it:
- Fill every section you have real material for; leave a section's body blank (keep the heading) when you don't, rather than padding it. Blank is meaningful — it tells consumers "propose this" or "not defined yet."
- **Synthesize, don't transcribe.** Even the API surface is rewritten for a reader, not pasted from the route file.
- Put every genuine uncertainty in **Assumptions / open questions** — inferred persona, assumed field types, behaviors you couldn't confirm. Honest gaps beat confident guesses.
- Keep it tight. A reader should grasp the feature without opening the codebase; that means clarity, not exhaustiveness.

If a `docs/specs/<feature-slug>.md` already exists, read it first and update in place rather than clobbering — preserve human-authored sections (often Intent/Persona/Screens) unless the user asks to regenerate them.

### 5. Hand off

After writing, tell the user the path and give a two-or-three-line summary of what the spec captures and, critically, **what's in Assumptions** — those are the things a human should verify. Then point at what's next: the spec is ready for the wireframe-preview skill ("wireframe this from docs/specs/<slug>.md") or for a teammate to read directly. Don't offer to build UI yourself — that's a different skill's job.

## Examples

**Example A — repo mode, full feature.** User: "Generate a spec for the refund work on this branch."
- Step 1: repo access; user named a branch. `git diff main...refunds`.
- Step 2: extract — `POST /refunds` (request: order_id string required, refund_reason string required, amount number optional; response: refund_id, status enum pending|completed|failed; 422 on bad amount), new column `refunds.refund_reason`, auth: admin-only (403 otherwise), side-effect: customer confirmation email.
- Step 3: infer — Intent: "an admin issues a refund against an order, recording a reason; the customer is emailed a confirmation." Persona: admin (primary), customer (notified). Proposed screens: Refund form (default, error, permission-denied), Order detail (shows refund), Customer email/confirmation view. Frontend impact: "Order detail needs a Refund button (admin-only — hide/disable for others); refund form needs a required reason input and must handle the 422; order view should display refund status."
- Step 4: write `docs/specs/refund-flow.md`, all sections filled, Assumptions notes "amount defaulting to full refund is inferred from the optional field — confirm."
- Step 5: summarize, flag the assumption, suggest wireframing from it.

**Example B — pasted mode, partial.** User pastes two endpoint signatures, no schema. "Here's what I'm building, write it up for the frontend."
- Step 1: pasted mode.
- Step 2: extract what the signatures give (paths, methods, visible params); field types unknown where not shown.
- Step 3: infer intent/persona/screens from the endpoint names and the user's framing; Frontend impact from the endpoints.
- Step 4: write the spec; API surface filled where the paste was explicit, types left as "(type?)" and listed in Assumptions; Field changes blank (no schema given).
- Step 5: summarize; flag that field types and data changes need confirming since no schema was provided.

**Example C — fast path, product-trivial.** User: "Document the GET /users/:id endpoint for the frontend."
- A plain read endpoint: no new screen, persona, permission, or side-effect. Take the fast path.
- Write a minimal `docs/specs/user-profile-get.md`: Intent ("lets the frontend fetch a single user's profile by id") + API surface (the endpoint with an example response, 404 case). All other sections left blank.
- No full PM-reasoning pass; the one-line Intent keeps the contract intact for any consumer.

## Worked example — a rendered spec

This is what a full-path spec file looks like written out. Note the **deliberately blank section** (Events) and the **Assumptions entry** — both are part of the contract discipline, not omissions to apologize for.

```markdown
# Feature spec: refund-flow

## Intent
Lets a support admin issue a refund against an order, recording a reason. The
customer appears to be notified afterward (see Assumptions).

## Persona
- Support admin (primary — issues the refund)
- Customer (secondary — receives the confirmation, does not act)

## Screens & states
- Refund form — admin enters a reason and amount, submits. States: default, error, permission-denied
- Order detail — shows refund status and a Refund button. States: default (button shown to admins, hidden otherwise)
- Customer confirmation — what the emailed customer lands on. States: default

## API surface
- POST /refunds — issue a refund against an order
  - Request: order_id (string, required), refund_reason (string, required), amount (number, optional)
  - Response: refund_id (string), status (enum: pending | completed | failed); 422 on invalid amount
  - Triggered from: Refund form, Submit button

## Auth / permissions
- POST /refunds requires role: admin (403 otherwise)
- Refund button on Order detail is admin-only

## Field / data changes
- refunds.refund_reason — new TEXT column (required)
- orders.status — modified: adds "refunded" value

## Events / side-effects

## Frontend impact — the "so what"
- Order detail needs a Refund button, gated to admins (hide or disable for others)
- Refund form needs a required reason input and an amount field, and must surface the 422 inline
- Order detail should display refund status once issued
- Likely no optimistic UI here — the server-side permission and amount checks can reject

## Assumptions / open questions
- amount being optional is read as "defaults to full refund" — confirm with backend
- the customer confirmation is assumed to be an email; whether there's also an in-app screen is unclear
```

Notice: Events / side-effects is left blank because nothing in the input confirmed one (the "customer is emailed" claim lives in Assumptions as unconfirmed, not asserted as a side-effect). That blank is information — a consumer reads it as "no confirmed side-effects," and a human knows to fill it if there is one.

## Keep it honest and lean

Two failure modes to avoid: transcribing (dumping the OpenAPI file verbatim — adds no value) and inventing (stating an inferred persona or field type as fact). Stay in the middle: synthesize the real facts, reason openly about what they mean, and put every guess where the reader can see it's a guess.
