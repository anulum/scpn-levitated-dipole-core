<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN Levitated Dipole Core — VALIDATION
-->

# Validation

Every gate currently active in this repository, with its exact scope,
followed by the evidence record of each implemented capability.

## Local gates

| Gate | Command | Scope |
| --- | --- | --- |
| Lint | `ruff check .` | all Python under `src/`, `tools/`, `tests/` and `benchmarks/` |
| Format | `ruff format --check .` | same scope |
| Typing | `mypy --strict src tools tests benchmarks conftest.py` | zero errors, strict mode |
| Tests + coverage | `pytest -q --cov=src --cov=tools --cov-branch --cov-fail-under=100` | 100 % statement and branch coverage of `src/` and `tools/` |
| Domain manifest | `python3 tools/validate_reactor_domain.py reactor-domain.json` | schema, registry version/digest, exact configuration set, capability inventory shape and ceiling rule, safety boundary |
| Studio descriptor | `python3 tools/derive_studio_descriptor.py --check` | committed descriptor byte-identical to a fresh derivation |
| Capability inventory | `python3 tools/generate_capability_inventory.py --check` | committed inventory byte-identical to a fresh generation |
| Licensing | `reuse lint` | REUSE 3.x compliance of the full tree |
| Workflow lint | `actionlint` | all files under `.github/workflows/` |
| Workflow modularity | `python3 tools/audit_workflows.py` | distributed workflow inventory: single ownership per job, coordinator/gate contract, action pinning, size ceilings |
| Installed wheel (CI only) | `python -I tools/installed_package_check.py --mode base\|cad --checkout <checkout>` in clean environments holding the built wheel with the kernel library (base) or with the CAD extra (cad) | package imported from site-packages, `py.typed` shipped, metadata version and kernel requirement, configuration round trip, deterministic level-0 record and tessellated model of the anchor coil set; base must raise `CadUnavailableError` for a CAD request, cad must build a B-rep model with its STEP digest |
| Documentation | `python3 tools/preflight.py --only docs` | UTF-8 readability and relative-link integrity of every Markdown file |
| Orchestrated | `python3 tools/preflight.py` | fail-closed run of all gates above |

## Workflow gates

Definitions are present in-repository; they run on the hosted platform
only once a remote exists under separate owner authority.

The hosted surface is modular: `ci.yml` is a coordinator that carries
only trigger policy, two reusable-workflow calls, and one stable
fail-closed `gate` job aggregating every category (failure,
cancellation, and unexpected skips all fail the gate). Every job is
declared and owned exactly once in the versioned inventory
`.github/workflow-inventory.json`, which the workflow-modularity guard
verifies locally and in hosted CI.

| Workflow | Purpose |
| --- | --- |
| `ci.yml` | coordinator and stable required gate |
| `reusable-static-policy.yml` | lint, format, typing, domain policy, workflow guard |
| `reusable-tests.yml` | tests with complete statement and branch coverage |
| `reusable-package.yml` | wheel build and installed-wheel checks in clean base and CAD environments |
| `pre-commit.yml` | exact pre-commit parity |
| `codeql.yml` | Python code scanning |
| `security-audit.yml` | secrets, dependency, licence, and workflow policy |
| `docs.yml` | strict documentation and link validation, no deployment |
| `sbom.yml` | reproducible dependency inventory, no release |
| `scorecard.yml` | read-only supply-chain analysis |

## Shared ecosystem gate

From the monorepo root:

```bash
python3 agentic-shared/scripts/repository_tier0_scaffold_audit.py \
  03_CODE/SCPN-REACTOR-SYSTEMS/repositories/SCPN-LEVITATED-DIPOLE-CORE --json
```

checks the pre-publication local-scaffold profile. This published repository
has an authorised origin remote, so the bootstrap profile's zero-remote
requirement is not an applicable acceptance gate. Retain its diagnostic
output and verify the repository gates above; never remove the remote
or rewrite external source records to satisfy the bootstrap profile.

## Device configuration model

Evidence record of the `device_configuration_model` capability
(`computational_prototype`; design record: `docs/adr/0002-device-configuration-model.md`).

What is exercised, all under the 100 % statement-and-branch coverage gate:

- Validated frozen parameter objects (`FloatingCoil`,
  `LevitationEnvironment`, `DeviceConfiguration`) rejecting non-finite
  values, non-positive extents, and a non-superconducting floating coil
  (the hard levitation invariant; LDX-class design, Garnier et al.,
  Fusion Eng. Des. 81 (2006) 2371, PDF p. 1) — every rejection branch is
  tested.
- Derived quantities from standard magnetostatics: the coil magnetic
  moment `m = pi R^2 I` and the axial dipole force `F = m dB/dz`.
- An advisory consistency finding, reported and never clamped: a
  levitation force below the coil weight `M g`.
- Canonical serialisation (sorted keys, NaN/infinity rejected on both
  emit and parse), SHA-256 digest identity, and a strict round-trip
  parser that refuses unknown fields.
- A data-only pin equality check binding the model to the SPO reactor
  registry version and digest declared in `reactor-domain.json`.

Bounded claims — what is NOT claimed:

- No parameter set describes, approximates, or validates any real
  machine; every exercised parameter set is a synthetic test fixture.
- The estimates are advisory force-balance checks, not equilibrium,
  confinement, or stability results; no benchmark, dataset, solver,
  controller, or experimental correlation exists in this repository.

## Diagnostic and clock semantics

Evidence record of the `diagnostic_clock_semantics` capability
(`computational_prototype`; design record: `docs/adr/0003-diagnostic-clock-semantics.md`).

What is exercised, all under the 100 % statement-and-branch coverage gate:

- The nullable `timing_uncertainty_s` member, declared `null` on every
  channel because no event-relative candidate is applicable here; a
  non-null value is refused. This keeps the channel shape identical across
  the portfolio under envelope 1.1.0.
- Validated frozen declaration objects (`ClockModel`,
  `DiagnosticChannelPlan`, `DeferredCandidate`, `DiagnosticPlan`)
  rejecting catalogue misalignment: inapplicable candidates,
  inadmissible carriers, evidence-vocabulary mismatches, incompatible
  clock kinds, Nyquist violations, and incomplete candidate coverage —
  every rejection branch is tested.
- A data-only pin (`ObservabilityBinding`) to the SPO
  observability-profile catalogue release `1.0.0`
  (`d70c0de696534e5a77066ef8420cf7ca17bc4d7321984b0ac83523dbc1dce609`),
  bound in turn to reactor registry `1.0.0`; a plan pinned to any other
  release is rejected.
- A reference plan mirroring canonical practice with synthetic
  declarations: flux loops, interferometer, drive reference, interchange probe array, synthetic oscillator, each bound to its clock domain.
- Advisory checks against declared synthetic design bounds: an
  interchange/entropy-mode band of 1 Hz–10 kHz, a drive band of 1 MHz–200
  GHz and a ~10 s shot-duration bound. They were earlier credited to Garnier
  et al. (2006) and Post (1987); the filed LDX design paper (Garnier et al.,
  Fusion Eng. Des. 81 (2006) 2371) prints related numbers but not these
  bounds: ECRH at 2.45 and 6.4 GHz, shots typically under 0.3 s with
  steady-state operation above 10 s as a goal, and mechanical modes of the
  levitated coil below 10 Hz, and Post (1987) is not on file, so the
  attribution was removed (2026-10-31). Findings are reported, never
  clamped.
- Canonical serialisation (sorted keys, NaN/infinity rejected on both
  emit and parse), SHA-256 digest identity, and a strict round-trip
  parser that refuses unknown fields.

Bounded claims — what is NOT claimed:

- No channel describes a real diagnostic, measurement, or facility;
  every plan is a synthetic declaration of HOW evidence slots would be
  bound, marked `synthetic=True` by hard invariant.
- No SPO semantic-profile ingress is declared; the profile registry
  `ingress_state` for this device family remains `not_declared`, and
  no adapter, producer, or handoff exists in this repository.

### Portable plan envelope

The `diagnostic_clock_semantics` capability additionally exercises a
producer-owned portable envelope
(`src/scpn_levitated_dipole_core/plan_envelope.py`,
`scpn.reactor-diagnostic-plan-envelope.v1` version `1.0.0`): one
canonically serialised object carrying the exact project identity and
owned configurations, the capability and its maturity, the
synthetic/review-only/non-actuating statements, both SPO registry pins,
the SHA-256 digest of the inner canonical plan, the producer revision,
and fixed no-observation/no-control non-claims. The committed immutable
fixture (`tests/data/plan_envelope_fixture.json`, byte hash pinned in
the tests) is verified together with positive, tamper, wrong-project,
wrong-configuration, registry-drift, duplicate-member, and non-finite
rejection paths, all under the 100 % coverage gate. The envelope claims
nothing beyond the enveloped synthetic declaration.

### Typed frames, clock relations, and acquisition geometry

The deepened model adds typed reference frames (per-repository allowed
`FrameKind` subset; every noncyclic `coordinate_frame` binding must
reference a declared frame), clock synchronisation relations
(synthetic offset/uncertainty BOUNDS between declared non-simulation
clocks with an explicit method statement — no correlation evidence is
claimed and no clock is mapped to physical wall time), and per-channel
acquisition windows and element counts with device-cited advisory
scales. Both decoders are hardened per the SPO intake architecture:
recursive exact-key refusal in every nested entry, duplicate-member
refusal, and byte-canonical refusal (a document that is not exactly
canonical bytes is rejected). The envelope is `1.1.0`, adding
`manifest_sha256` — the SHA-256 of the committed canonical
`reactor-domain.json` — verified in tests against the committed file.
All declarations remain synthetic; nothing here observes or controls
anything.

### Signal inventories, frame transformations, and clock topology

The depth slice (envelope `1.2.0`; a `1.1.0` document is refused by the
`1.2.0` codec and vice versa — no defaults, no cross-version coercion;
`1.1.0` remains historical custody at the consumer) adds three typed
declaration surfaces, every branch under the 100 % statement-and-branch
gate:

- A per-channel **signal inventory** (`SignalDeclaration`: identifier,
  quantity, unit, role, description). Hard rules: non-empty, unique and
  sorted; exactly one `carrier`; no `timing_marker` (no
  event-relative candidate is applicable); numerical-only
  channels declare a single `phase`/`rad` carrier. Quantity and unit are
  declared tokens — no SI or UCUM validation is performed or claimed —
  and no declaration creates or overrides a candidate, carrier,
  observation, or phase: the candidate profile stays authoritative. An
  advisory flags a multi-element cyclic array without an amplitude
  signal.
- **Frame transformations** (`FrameTransformation`) between declared
  frames: kind admissibility fixed by frame-kind pair (`flux_mapping`
  for machine↔flux, flux↔Boozer, field-line↔machine; `projection` for
  blanket↔machine; `rigid` for chamber↔beamline), `equilibrium_dependent`
  exactly for flux mappings, at most one transformation per frame pair,
  sorted by source then target, and — with two or more frames — a
  connected transformation graph. Methods are declarations;
  `evidence_claimed` is always `False`.
- A **clock topology** (`ClockDomain`, `ClockTopology`): every physical
  clock in exactly one domain, the simulation clock in none; a domain
  holding a facility clock is rooted there, otherwise at its shot-event
  epoch; every non-root member declares a relation to its root; every
  non-reference root declares a relation to the reference root (star);
  relations must not form a cycle. The reference plan declares one
  domain (`clk_facility` root, `clk_shot` member); multi-domain rules
  are exercised by test-constructed plans. Scopes are declarations;
  `mapping_state` stays `unmapped`.

## Level-0 device physics

`src/scpn_levitated_dipole_core/physics/`. Closed-form evaluation of the
relations the filed source prints, on four declarations of what the
configuration does not carry. Design record: ADR 0005.

Source: D. T. Garnier et al., *Fusion Engineering and Design* **81**
(2006) 2371, SHA-256 `4e3015fd…`, verified against the repository's
papers ledger before reading. **Every value was read off pages rendered
at 180 dpi**, never off the PDF text layer.

### What is anchored

Two printed numbers come back out of relations they were not fitted to.

| Quantity | Relation gives | Printed | Status |
| --- | --- | --- | --- |
| resonant field at 6.4 GHz | 0.228633 T | 0.23 T | **anchor**, exact at 2 s.f. |
| F-coil charge at 300 A C-coil | 933.19 kA-turns | 930 kA T | **anchor**, exact at 2 s.f. |
| ampere-turns at the operational current | 1.303 MA-turns | "> 1.2 MA" | consistent with the printed floor |

The second is the stronger of the two: two inductances and a charging
current, printed on two different pages, go through flux conservation
and the printed turn count, and a fourth printed number comes out.

**This source rounds rather than floors**, unlike a sibling family's
source in this group, and a test asserts the difference so the
convention is not carried across again.

### What does not reproduce

| Printed | Source's own numbers give | Status |
| --- | --- | --- |
| "over 1.5 MA turns" | 1.303 MA-turns at the operational current; 1.322 MA-turns at the maximum charge | **not reproduced** |

Checked at the maximum charge and not only at the operational current,
because a claim that a figure is unreachable has to be tested where the
numbers are largest. It anchors nothing and no input was adjusted until
it appeared.

### What disagrees with itself, and is reported rather than resolved

**The levitation relation differs from the standard force balance by
exactly two.** The source prints `B_r = M_d g / (2 pi a I_d)` and states
that `a` is the average **diameter**. The loop force balance uses the
circumference `2 pi R`, so the printed form read literally returns half
what the balance requires. Both are computed — 0.986 mT and 1.973 mT —
the ratio is a field of the record, and neither is adjusted. The source
prints no value of that field, so nothing anchors either; both are
ordinary millitesla numbers, so neither is absurd.

**Two printed statements about one current differ by 1.4 %.** The
printed inductances at the printed maximum charging current induce
1846.4 A; the source prints the operational current as 1820 A. The ratio
is reported and **gated nowhere**, because the source does not reconcile
them and a threshold would be a criterion no source states.

### What is declared, and said to be declared

- **The axial field gradient at the floating coil** is printed nowhere.
  The source gives a levitation-coil separation, an operating field
  inside that coil's own winding, and the required-field relation. The
  anchor fixture **derives** the gradient that balances the printed
  weight exactly, so the configuration sits at a levitation margin of
  one rather than at a comfortable number chosen to pass.
- **The field at the pressure peak** is derived by inverting the
  source's own beta definition on its own printed numbers. It is not an
  anchor and the non-claims say so.
- **The flux-tube volume expansion** is a consistency instrument: the
  source prints the adiabatic index and a pressure ratio it says is
  reachable, and prints no flux-tube volume anywhere.

### What is superseded

The configuration's own `levitation_force_n()` evaluates `F = m dB/dz`
on a **single turn**, because the configuration carries no turn count;
the source's coil has 716. The record reports both forces and takes its
margin from the winding. A test asserts the two differ by exactly the
declared turn count. The configuration is not wrong — it documents
itself as a rough instrument and cannot do better without a field it
does not have.

### Non-claims, each asserted by a test

- Nothing is integrated in time; no equilibrium is solved, no transport
  equation evaluated, no stability spectrum computed.
- The cyclotron resonance is non-relativistic, while the source's own
  hot electrons reach tens of kiloelectronvolts, where the relativistic
  mass shift moves the resonance.
- The plasma quantities describe **one published discharge of one
  experiment** and are not a design point, an average or a projection.
  The source's own two displaced-peak betas, 23 % and 18 %, bracket the
  quoted 21 % and are carried so the quoted value is visibly one of
  three.
- A beta above one is admitted rather than refused: the source defines
  its regime as `beta > 1`, and a validator with an upper bound of one
  would have refused the condition this family exists to model.
- No value describes or validates any real machine or shot; an anchor
  reproduces a number a filed source prints and nothing further.

## Device 3D model

Evidence record of the `device_3d_model` capability
(`computational_prototype`; design record
`docs/adr/0006-device-3d-and-cad-models.md`; contract
`docs/DEVICE_3D_MODEL_CONTRACT.md`; kernels `geometry_unit_circle`,
`geometry_mesh_contract`, `geometry_primitives` and
`numerics_transcendental` of `scpn-reactor-kernels` at commit
`c83745c6011d9b0ea6c413cf0b7d607c724090e7`).

The coil set is five annular tubes per state, built entirely from the
shared library; no geometry is implemented in this repository.

What is exercised, all under the 100 % statement-and-branch coverage
gate:

- **The three printed diameters nest.** The cryostat's outer limiter
  diameter (1.140 m), the charging station's (1.157 m) and the charging
  coil's bore (1.300 m) are printed in three different places and must be
  consistent for the machine to be assemblable. The test asserts the
  nesting and the 17 mm and 80 mm clearances it implies, and a separate
  test asserts that a floating coil too large for the bore is **refused**,
  so the nesting is a gate rather than a remark.
- **The four declared dimensions each carry their reading.** The two
  sub-coil outer diameters make the pack continuous, and the gaps they
  produce are asserted to be exactly zero while remaining **reported and
  never gated**; the cryostat height is asserted equal to half the
  difference of its two printed diameters, the circular-cross-section
  reading of the word "toroidal"; the levitation coil height is asserted
  equal to the sum of the printed plate, sheet and tape thicknesses.
- **One printed relation that nearly closes** is carried as a number:
  2800 turns of 0.168 mm tape span 470.4 mm against a printed radial span
  of 455.0 mm, a ratio of **1.0338**, which the source's "double pancake"
  wording does not predict. Reported, resolved nowhere.
- **The two states place five bodies each**, share the four floating-coil
  bodies vertex for vertex, differ in the fifth, and digest differently.
  The levitation coil is asserted at the **printed** 1.610 m and the
  charging coil at the **declared** zero offset. The three sub-coils are
  asserted to share one vertical centre, which the source prints.
- **The mesh deficit is the inscribed-polygon deficit exactly**, scanned
  at 8, 16, 32, 64, 128 and 256 segments and agreeing with
  `1 - (n / 2 pi) sin(2 pi / n)` to eleven relative digits. An annular
  tube is bounded by two circles of the same segment count, so both radii
  shrink by the same ratio and the volume scales by exactly that ratio:
  the bound is **attained**, not approached.
- **Refusals**: an unknown state at both the builder and the record; a
  body set that does not match the state it claims; every inadmissible
  dimension including equal and inverted diameters; sub-coils out of
  radial order; a non-positive or non-finite levitation separation; a
  non-finite charging offset.
- **The record** is canonical, digests stably, names the unit of every
  numeric field, and its non-claims name the torus it does not build, the
  vacuum vessel it does not model and the transformation it does not
  define.

## Device CAD model

Evidence record of the `device_cad_model` capability
(`computational_prototype`; same design record; kernels
`cad_brep_solids`, `cad_faceting`, `cad_evidence` and `cad_step_export`
at the same commit). The tier-G2 back-end is an optional `cad` extra and
the tests skip hermetically without it.

Measured on this body set, over the ten body placements of the two
states, and **not** reused from a sibling family:

| Quantity | Measured |
| --- | --- |
| B-rep volume and area against the analytic forms | within `1e-14` relative |
| faceting deficit as a fraction of its `2 d / r` bound | `0.0472` to `0.1195` |
| tier-G1 mesh deficit against the polygon bound | equal, to twelve significant figures |

- **The faceting fraction is a range and not a number.** The bound falls
  as a body's inner radius grows while the mesher's deviation does not,
  so the widest-bore body sits at more than twice the fraction of the
  narrowest. The test asserts the whole range and asserts that the ratio
  between the extremes exceeds two, so a future change that flattened the
  spread would be noticed.
- **The mesh-difference check is tight.** Because the tier-G1 deficit
  equals the polygon bound rather than sitting under it, the margin of
  that check is exactly the faceting deficit. A test asserts that the
  margin equals the faceting deficit to five per cent, which is the
  statement that the check has no hidden slack.
- **Every body declares a real curvature radius.** No body of this device
  is a prism, so no smallest radius is `None` and the library's bound is
  a real bound for all five. A sibling family had to pass `None` for its
  prisms precisely because a curvature bound computed from a number that
  is not a curvature would pass whatever the mesher did.
- **The STEP export is deterministic**: the same model exports the same
  bytes, so its digest is a digest.
- **Refusals**: an unknown state at the assembly builder, the radius
  helper and the model builder alike.
