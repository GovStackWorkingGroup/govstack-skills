---
name: adapter-generator
description: DRAFT. Use to generate a GovStack Adapter, the component that lets an existing software product offer the interface of a GovStack specification, from two inputs — the Target Specification and the Adapted Product's native API. The skill reads the Adapter specification (bb-adapter) itself. Trigger on "build an adapter for <product> to <BB spec>", "make <product> conform to the <BB> API", "generate the mapping specification / adapter descriptor for <product>", "can <product> be adapted to <BB>". Produces a classification of operations, a Mapping Specification, an Adapter Descriptor, a native API simulator, mapping tests and the Adapter code, in that order. Not for writing or editing the Adapter specification itself (use spec-mechanics and the requirements skills), not for multi-step, asynchronous or outbound integrations (those belong to the Workflow Building Block), and not for explaining what an adapter or a Building Block is (use govstack-concepts).
---

# Generate a GovStack Adapter

> Draft. The Adapter specification is at 0.1-draft and its requirement labels (EXP-6, MAP-5, ...)
> are working labels. Re-read the requirement files on every run; do not rely on the labels
> quoted here staying stable.

Read `govstack-concepts` first if the terms Building Block, specification or conformance are
not already clear. This skill does not re-explain them.

## Read the Adapter specification first

The Adapter specification is not an input. Read it yourself at the start of every run,
without asking the user for it.

1. Find `bb-adapter` through `${CLAUDE_PLUGIN_ROOT}/shared/corpus-map.md`. Use the local
   copy if there is one.
2. If there is no local copy, read it from the remote the corpus map names
   (`GovStackWorkingGroup/bb-adapter`, default branch).
3. Read `requirements/*.md`, `resources/api.yml`, `resources/implementation-guide.md`,
   `resources/examples.md`, `introduction/scope.md`, `introduction/terminology.yml` and
   everything in `ADR/`.
4. Note the version in `metadata.yml` and the commit you read. Both go in the conformance
   walk-through.

If the specification cannot be read from either place, stop and say so. Do not work from
memory of it, or from the labels quoted in this file.

## The two inputs

Do not start until both are in hand. If one is missing, ask for it; do not guess it.

| Input | What to obtain | Where |
|---|---|---|
| Target Specification | Its API description **and** its requirement files, at one named version | The user names the Building Block and version. Read it from the `bb-*` repo of that Building Block; see the corpus map |
| Adapted Product | Native API documentation (OpenAPI, WSDL or prose), the product versions in use, and a handful of realistic native records with personal data removed | Supplied by the user |

Give the requirement files as much weight as the API descriptions. The rules that generated
adapters break most often (no invented values, one write per request, no silent retries, no
payloads in logs) are in the requirements, not in any API description.

Never accept native credentials as an input. They stay out of the prompt, the repository and
the Mapping Specification.

## Workflow

Follow the build sequence in `resources/implementation-guide.md` of the Adapter
specification. It is the source; the steps below only fix the order and the stop points.

1. **Classify every operation** of the Target Specification with the table in
   *Is an Adapter the right tool?*. Mark each `SUPPORTED`, `PARTIAL` or `NOT_SUPPORTED`.
2. **Stop and report** the classification before producing anything else. If most operations
   need several writes, retries, compensation or a result that arrives later, say that an
   Adapter is the wrong tool and stop.
3. **Write the Mapping Specification** (MGT-1): native calls per operation, field tables in
   both directions, code maps, error mappings, gaps. **Stop for human review.** Someone who
   knows the product's data must approve it before any code is written.
4. **Write the Adapter Descriptor** from the approved Mapping Specification, and validate it
   against the descriptor schema in `resources/api.yml`.
5. **Build a simulator of the native API** from the documentation and sample records.
6. **Write the mapping tests**: one per mapping rule and per code map, in both directions.
7. **Implement the Adapter** until the mapping tests pass. Ask which build approach the team
   wants (custom code, gateway, integration platform, service bus); the specification does
   not prescribe one.
8. **Run the Target Specification's own tests** against the Adapter and the simulator.
9. **Produce a conformance walk-through**: every requirement of the Adapter specification's
   core, and of each claimed extension, with where its evidence is.

## Outputs

| Artefact | Requirement it serves |
|---|---|
| Operation classification | DSC-2, DSC-3 |
| Mapping Specification | MGT-1 |
| Adapter Descriptor | DSC-1 to DSC-5 |
| Native API simulator | MGT-4 |
| Mapping tests | MGT-3 |
| Adapter code and mapping artefacts | Core, plus claimed extensions |
| Conformance walk-through | All; evidence for the AUDITABLE ones |

## Rules that are dangerous to get wrong

- **Never invent data.** When the product holds no value for a required field, do not fill in
  a plausible default to make the response validate. Declare the gap in the Adapter
  Descriptor and mark the operation `PARTIAL` or `NOT_SUPPORTED` (MAP-5, DSC-3).
- **Stay synchronous.** Answer in the same exchange. Do not queue, poll for a later result or
  convert between synchronous and asynchronous interfaces (EXP-6; ADAPTER-TDR-2026-12-1, direction agreed, record still open).
  Such operations are `NOT_SUPPORTED`, with a note pointing to the Workflow Building Block.
- **One write per request.** At most one state-changing native call per request, unless the
  native API runs several as one atomic transaction (EXP-8).
- **No retries of non-idempotent calls**, and none added "for resilience" (ERR-5).
- **A gap never widens access.** If the product's permission model cannot express the
  narrower permission the Target Specification asks for, the Adapter enforces it itself or
  the operation is `NOT_SUPPORTED`.
- **An unmapped code is an error**, not a value to pass through (MAP-7).
- **No payload values in logs** by default, and nothing native in error responses
  (TRC-4, ERR-4).

## What this skill does not do

- It does not decide that a product conforms. It produces an Adapter and the evidence; the
  assessment is someone else's.
- It does not build adapters that go beyond the specification. Teams will build those, and
  the specification does not forbid them, but this skill generates the GovStack-style Adapter
  the specification describes. Say so when a request crosses that line.
- It does not cover outbound integration (an existing system calling a Building Block) or
  batch synchronisation.

## Open points in this draft

- Whether `references/` should carry templates for the Mapping Specification and the
  conformance walk-through, or whether those belong in `bb-adapter` itself.
- How the skill finds the Target Specification's test suite, once the corpus map records
  where those live.
- Whether one build approach should have a worked reference implementation.
