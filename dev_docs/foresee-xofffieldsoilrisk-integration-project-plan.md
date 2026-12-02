# FORESEE integration into xOffFieldSoilRisk

## Project plan for a modular earthworm-effects Component

**Prepared:** 2 December 2026  
**Status:** Planning only; no implementation requested or performed  
**Primary scientific source:** *FORESEE: A mechanistic framework for integrating exposure, behaviour and effects of soil organisms*  
**Repository under review:** `xlandscape/xOffFieldSoilRisk`  
**Upstream model reviewed:** `FORESEE-netlogo/FORESEE-e`, commit `2ab920b92c6e8da537c51e82e99345d1fe918785`  
**Estimate owner:** xLandscape expert

---

# Part I — General plan

## 1. Executive summary

FORESEE can be integrated into xOffFieldSoilRisk as a discrete effect Component, but it should not be connected directly to the present landscape-exposure outputs. The model expects a complete daily soil environment at 1-cm vertical resolution to 1 m depth, whereas the current xOffField chain principally supplies horizontal runoff and spray-drift exposure in `g/ha` and a later uniform soil mixing calculation. The missing bridge is a validated environmental-profile provider for depth-resolved concentration, moisture and temperature.

The recommended approach is **wrapper first, port later only if justified**:

1. Preserve the upstream NetLogo FORESEE-e scientific engine and pin an approved revision.
2. Add an xLandscape `Foresee` Component that validates inputs, materialises FORESEE scenario files, invokes NetLogo headlessly, checks run success, parses BehaviorSpace output and stores typed population/effect results.
3. Add or select an upstream `ForeseeSoilProfile`-style provider that creates daily 100-layer profiles for each selected scenario/patch.
4. Define a defensible spatial sampling design before execution; do not assume one expensive stochastic individual-based simulation per 1 m² landscape cell.
5. Benchmark the wrapper against an upstream FORESEE validation experiment before using it in new landscape scenarios.

The recommended project is divided into two deliverable levels:

| Outcome | Scope | xLandscape-expert effort |
| --- | --- | ---: |
| **A. MVP adapter** | FORESEE wrapper with an approved, supplied daily soil-profile input; one representative patch; technical benchmark; xLandscape store integration | **260–464 h; base 336 h** |
| **B. Production baseline** | MVP plus a production profile adapter/provider, spatial selection, robust Monte Carlo design, performance work and release hardening | **356–760 h; base 532 h** |

At a 40-hour week, the base estimates are approximately **8.4 person-weeks for the MVP** and **13.3 person-weeks for the production baseline** from the xLandscape expert. A cautious elapsed schedule is **10–12 calendar weeks for the MVP** and **16–22 weeks for the production baseline**, because licensing, FORESEE science review, profile data provision and performance acceptance are external dependencies.

### 1.1 Feasibility conclusion

**Technical integration: feasible.**  
**Direct use of current xOffField exposure output: not yet scientifically complete.**  
**Full per-cell landscape IBM execution: not recommended without a prior performance and spatial-scaling decision.**  
**Immediate implementation: conditional on the Gates 0–2 below.**

## 2. What FORESEE contributes

The publication describes FORESEE as a modular, spatially explicit individual-based model for soil organisms. FORESEE-e integrates:

- **Environment/exposure:** daily depth-dependent pesticide concentration, soil moisture and temperature, plus organic matter and bulk density.
- **Movement/behaviour:** ecological-type-specific earthworm movement driven by environmental conditions and food.
- **Toxicology:** reduced GUTS for mortality and DEB-TKTD modes of action for sublethal effects.
- **Population/life cycle:** DEB-based individual development, reproduction and interactions.

The current FORESEE-e implementation represents:

- `Lumbricus terrestris` (anecic);
- `Aporrectodea caliginosa` (endogeic);
- `Eisenia fetida` (epigeic).

The publication’s carbendazim case reproduced seasonal population patterns and treatment effects for two focal species over roughly two years. This is useful evidence of scientific relevance and of an end-to-end benchmark. It is not proof that FORESEE is automatically valid for every substance, species, soil, climate or xOffField landscape configuration.

### 2.1 Known model limitations to carry into the project

- Additional species require substantial biological, ecological and toxicological parameterisation.
- Reproduction, diapause, feeding and territorial assumptions require care when transferring species.
- Movement calibration and spatial scaling, especially for anecic worms, remain uncertain.
- Toxicity evidence may be sparse between observation times.
- Stochastic population simulations can be computationally expensive.
- Horizontal FORESEE dimensions do not directly represent an entire heterogeneous landscape.
- Upstream validation is narrower than the intended xOffField exposure-to-effect chain.

## 3. Integration decision

### 3.1 Recommended architecture

```text
Weather / PPM / LandscapeScenario
             |
             v
      Exposure and fate
             |
             v
  ForeseeSoilProfile provider
  - 1 cm x 100 depth layers
  - daily concentration
  - daily moisture
  - daily temperature
  - OM and bulk-density profiles
             |
             v
       Foresee Component
  - validate and convert units
  - materialise input files
  - launch pinned NetLogo
  - control seeds and replicates
  - parse population outputs
  - enforce timeout and cleanup
             |
             v
  X3dfStore population/effect outputs
             |
             v
  RiskAnalysis or a FORESEE-specific observer
```

The xLandscape composition remains sequential, and `Foresee` remains an ordinary `base.Component`. The upstream science is initially treated as an external model, consistent with the existing `RunOffPrzm` and `XSprayDrift` adapter patterns.

### 3.2 Why not port FORESEE to Python first?

A native port would duplicate DEB, DEB-TKTD, reduced-GUTS, movement and IBM logic and would create a second scientific implementation requiring its own model-equivalence validation. That is a materially different project. It becomes worth planning only if one or more of the following is demonstrated:

- upstream redistribution or runtime licensing cannot be resolved;
- NetLogo process overhead prevents the required workload;
- xLandscape needs in-process access to individual organisms or behaviour;
- the upstream code cannot be governed or maintained as required;
- interoperability requirements make Python a mandatory implementation language.

The plan therefore estimates an external-model adapter, not a scientific rewrite.

## 4. Scope

### 4.1 Included in the production baseline

- A defined xLandscape input/output contract for FORESEE scenarios.
- A pinned, headless NetLogo runtime and pinned FORESEE model revision.
- Strict schema, unit, scale, date and geometry checks.
- Versioned materialisation of `ini.txt`, `calendar.txt`, `OM.txt`, `rho.txt`, `temp.txt`, `theta.txt` and optional `conc.txt`.
- Species and toxicity file selection with checksums and provenance.
- Deterministic random-seed propagation and a documented nested-Monte-Carlo policy.
- Process invocation, timeout, exit-status checking, diagnostics, cleanup and retry rules.
- Parsing of daily population outputs into the X3dfStore.
- Integration tests, upstream benchmark tests, mass/unit conversion tests and performance tests.
- One approved environmental-profile provider path.
- Representative patch/field selection and landscape aggregation rules.
- User documentation, operational limits and a release decision.

### 4.2 Explicitly excluded

- Reimplementation of FORESEE equations in Python.
- New earthworm species calibration or new compound toxicokinetic/toxicodynamic parameter fitting.
- Regulatory endorsement of the xOffField–FORESEE chain.
- A scientifically final method for all-crop, all-species or all-compound use.
- One FORESEE IBM simulation for every raster cell by default.
- Full field trials or broad field validation.
- Silent fallback from treatment exposure to a zero-exposure/control run.
- Legal clearance by the xLandscape expert; rights approval is an owner/sponsor decision.

## 5. Key design decisions

| Decision | Recommended baseline | Decision gate |
| --- | --- | --- |
| Scientific engine | Upstream NetLogo FORESEE-e | Rights and governance approval |
| Component model | Wrapper `base.Component` with typed inputs/outputs | Contract review |
| Environmental profile | Separate provider from effect model | Provider benchmark approved |
| Treatment/control | Explicit paired simulations or a defined replicate design | Statistical/scientific review |
| Spatial execution | Representative scenarios/patches, stratified or selected by risk | Performance and transferability review |
| Stochasticity | Exactly defined FORESEE and xLandscape seed hierarchy | Reproducibility test |
| Output | Daily total/adult/juvenile abundance plus selected effect metrics and diagnostics | RiskAnalysis design review |
| Failure policy | Fail the component visibly on invalid/missing required data or unsuccessful process | Non-negotiable |
| Port | Deferred | Only after quantified bottleneck or license/governance issue |

## 6. Delivery phases and gates

| Phase | Duration at one xLandscape expert | Main outcome | Exit gate |
| --- | ---: | --- | --- |
| 0. Governance and technical spike | 1–2 weeks | Licence/rights position, model pin, runtime proof, profile-provider decision | **G0: permitted, runnable, pinned** |
| 1. Contract and MVP | 4–6 weeks | Typed component interface, file materialisation, headless run, CSV parser, one fixture | **G1: reproducible end-to-end technical run** |
| 2. Production environmental coupling | 4–6 weeks | Daily 100-layer provider, unit conversions, treatment/control and spatial selectors | **G2: profile and exposure contract benchmarked** |
| 3. Landscape and Monte Carlo hardening | 3–4 weeks | Composition, seed hierarchy, parallel-safe files, timeouts, aggregation | **G3: deterministic failure and representative workload pass** |
| 4. Verification and release | 2–4 weeks | Upstream benchmark, performance baseline, docs, provenance and release package | **G4: accepted limits and release decision** |

The phases are gates, not permission to hide incomplete work. If G0, G1 or G2 fails, the project should stop or re-estimate rather than continue around a missing dependency.

## 7. Headline schedule and staffing

### 7.1 Estimated xLandscape-expert hours

| Work package | Best | Base | Worst |
| --- | ---: | ---: | ---: |
| WP0 — Governance, spike and architecture | 32 | 48 | 64 |
| WP1 — Interface and file-contract design | 36 | 52 | 72 |
| WP2 — FORESEE adapter Component | 72 | 104 | 152 |
| WP3 — Production soil-profile provider | 80 | 120 | 176 |
| WP4 — Landscape, output and Monte Carlo coupling | 48 | 72 | 104 |
| WP5 — Tests, benchmark and performance | 64 | 96 | 136 |
| WP6 — Operationalisation, documentation and handover | 24 | 40 | 56 |
| **Production baseline total** | **356** | **532** | **760** |

**MVP subset:** **260 / 336 / 464 hours** (best/base/worst). It excludes the production profile provider and assumes a reviewed profile fixture or external supplier, while retaining contract checks, one end-to-end run, one benchmark, and required output parsing.

### 7.2 Staff assumptions

These estimates include xLandscape architecture, Component implementation, configuration, testing, debugging and documentation. They do **not** convert the following work into xLandscape-expert hours:

| Supporting role | Indicative separate effort | Purpose |
| --- | ---: | --- |
| FORESEE/earthworm modeller | 80–160 h | Scientific option interpretation, parameter provenance, benchmark review |
| Soil/environmental-fate modeller | 60–120 h | Depth profiles, concentration basis and PRZM/PEARL/provider semantics |
| Runtime/packaging support | 20–40 h | Java/NetLogo packaging, endpoint security and deployment |
| Statistical/Monte Carlo reviewer | 24–48 h | Replicate and aggregation design |
| Legal/repository owner | Not estimated | Rights, redistribution and upstream governance decision |

The ranges are planning estimates, not fixed-price commitments. Worst case rises when the selected profile provider must be created from scratch, the upstream model requires code changes, or benchmark differences require scientific investigation.

## 8. Major risks

| Risk | Effect | Initial rating | Mitigation / project response |
| --- | --- | --- | --- |
| No obvious upstream licence file | Bundling or redistribution may be blocked | Critical | Treat as G0; obtain an explicit rights decision before implementation |
| No production daily 100-layer environmental provider | Cannot run new landscape scenarios | Critical | Select or build provider as a separate gated work package |
| Surface `g/ha` confused with `kg/m³ soil` | Scientifically invalid treatment | Critical | Explicit dry-soil conversion, bulk density, depth interval and mass-balance tests |
| Missing `conc.txt` is silently accepted upstream | A nominal treatment can become a control | Critical | Pre-run schema check and `substance=true` assertion |
| Per-cell IBM execution too slow | Pipeline becomes operationally infeasible | High | Representative/stratified patch selector and early benchmark |
| Nested xLandscape/FORESEE MC doubles or biases variability | Replication becomes uninterpretable | High | Pre-declared seed hierarchy and statistical design |
| NetLogo/Java/process differences | Reproducibility and Windows deployment failures | High | Pin runtime, capture version/hash, timeout and smoke test |
| Wrong list orientation or date alignment | Exposure assigned to wrong day/depth | High | Golden file fixtures and round-trip parser checks |
| Upstream model change | Benchmark drift and unexplained outputs | High | Pin commit, archive dependencies, require version-impact review |
| Validation overclaim | Regulatory or scientific misuse | High | State model-use limits and separate technical/benchmark/field validation |
| Disk volume from each run | Parallel MC can exhaust storage | Medium | Compact outputs, bounded diagnostics, deterministic cleanup |

## 9. Project recommendation

Proceed only through **G0–G1 initially**. Authorise a short, separately reviewable spike to:

- resolve redistribution/use rights;
- pin the source and NetLogo runtime;
- run the supplied Ernst2021 BehaviorSpace case headlessly on Windows;
- define and review the soil-profile unit/depth/time contract;
- measure runtime, output size and repeatability.

If the spike succeeds, fund the MVP. Fund the full production baseline only after selecting a profile provider and agreeing the spatial sampling design. Do not fund a Python port in this project.

---

# Part II — Detailed plan

## 10. Current xOffField position

The existing `model/variant/mc.xml` composition runs components sequentially. It currently exposes:

```text
Weather / LandscapeScenario / PPM
    -> SprayDrift
    -> RunOffPrzm
    -> EnvironmentalFate
    -> DepositionToPecSoil
    -> RiskAnalysis
```

Relevant framework characteristics:

- Components subclass `base.Component`, declare inputs and implement `run()`.
- `Input` objects retain type, unit, scale, offset, element names and provider metadata.
- `Output` objects write through the configured store; `X3dfStore` is the normal per-MC store.
- `MCRun` resolves `FromOutput` links in XML order and executes each component once per Monte Carlo run.
- External-model wrappers materialise model files in a processing folder and use a subprocess.
- `RunOffPrzm` is the closest operational precedent for file materialisation, execution, marker/success verification, output parsing and store writes.
- `XSprayDrift` is a useful precedent for external-model data exchange and metadata propagation.

The present external-process helper writes stdout to the observer but does not provide a complete FORESEE-ready contract for nonzero exit status and timeout. A component-specific robust launcher, or a small backwards-compatible core enhancement, is therefore required.

## 11. FORESEE integration boundary

### 11.1 Proposed Component name and module

- XML/component name: `Foresee`
- Suggested module/class: `Foresee` / `Foresee`
- Optional provider/component name: `ForeseeSoilProfile`
- Optional downstream observer: `ForeseeAnalysis` or extensions to `RiskAnalysis`

The exact names remain subject to repository naming review.

### 11.2 Responsibilities

`Foresee` is responsible for:

1. Reading and validating all required typed xLandscape inputs.
2. Selecting the model revision, species, compound/toxicity file and treatment options.
3. Preparing an isolated processing directory.
4. Materialising NetLogo/FORESEE inputs.
5. Generating a deterministic BehaviorSpace command and seed plan.
6. Launching the pinned runtime.
7. Enforcing timeouts and checking exit/output completion.
8. Parsing and validating result dimensions, dates and replicate counts.
9. Writing xLandscape population/effect outputs with provenance.
10. Cleaning unneeded intermediates while retaining agreed diagnostics.

`Foresee` is not responsible for inventing daily profiles from incomplete data, fitting species/toxicity parameters, modifying the upstream equations or silently bypassing validation errors.

### 11.3 Proposed execution sequence

1. Resolve all inputs and provider identities.
2. Validate model runtime, model file and data-file checksums.
3. Validate date intersection and continuity.
4. Validate all 100-layer static and daily profiles.
5. Generate treatment/control seed pairs.
6. Build a private run directory.
7. Write scenario and parameter files atomically.
8. Create or select a machine-output BehaviorSpace experiment.
9. Run NetLogo with a timeout.
10. Confirm exit code, expected CSV and expected final date.
11. Parse, type and range-check outputs.
12. Aggregate replicate results according to the approved statistics.
13. Store results and a provenance manifest.
14. Remove oversized/temporary files according to retention policy.

## 12. Data contract

### 12.1 FORESEE-e upstream files

| File | Required shape | Meaning / upstream unit | Adapter obligation |
| --- | --- | --- | --- |
| `ini.txt` | 4 records | location; latitude; start day-of-year; first plotted/output day offset | Generate exact line-oriented NetLogo format |
| `calendar.txt` | one value per day | date list; accepted formats are day/month/year or month/day/year variants | Use one unambiguous canonical format |
| `OM.txt` | 100 values | organic matter, `g OM / g soil` | Convert and validate 0–1 range |
| `rho.txt` | 100 values | bulk density, `kg soil / m³ soil` | Convert from xLandscape values and validate |
| `theta.txt` | days × 100 | volumetric soil moisture, `m³ water / m³ soil` | Use agreed depth/date orientation; fail on missing days |
| `temp.txt` | days × 100 | soil temperature, `°C` | Use soil, not air, temperature |
| `conc.txt` | days × 100 | substance concentration, `kg substance / m³ soil` | Derive from a documented mass/volume basis; required when `substance=true` |
| species file | 38 ordered parameters | ecology, DEB and life-history parameters | Select immutable approved file and checksum |
| toxicity file | 18 ordered parameters | reduced GUTS and DEB-TKTD parameters | Select compound/species pair and checksum |

Upstream lists are bracketed and the continuous files plus `calendar.txt` must begin and end on the same day.

### 12.2 Candidate xLandscape input contract

| Input | Type/scale proposal | Source / required state | Validation |
| --- | --- | --- | --- |
| `ProcessingPath` | string/global | component configuration | unique per MC run and component |
| `NetLogoExecutable` | string/global | environment package | file exists and version/hash allowed |
| `ForeseeModelFile` | string/global | packaged/pinned upstream file | checksum must match manifest |
| `Species` | string/global | configuration | only approved mapping |
| `Substance` | string/global | PPM or scenario | compound key must map to tox file |
| `SpeciesParameterFile` | string/global | approved package/configuration | 38-value schema and checksum |
| `ToxicityParameterFile` | string/global | approved package/configuration | 18-value schema and checksum |
| `ScenarioLocations` | geometry-referenced | landscape selector/provider | valid patch/feature identifier |
| `Calendar` | dates / `time` | provider | continuous daily sequence |
| `Latitude` | float / global or scenario | landscape/provider | −90 to 90 degrees |
| `OrganicMatter` | float / `space/soil_depth` | profile provider | converted to g/g |
| `BulkDensity` | float / `space/soil_depth` | profile provider | converted to kg/m³ |
| `SoilMoisture` | float / `time,space/soil_depth` | profile provider | converted to m³/m³ and 0–1 |
| `SoilTemperature` | float / `time,space/soil_depth` | profile provider | converted to °C |
| `SoilConcentration` | float / `time,space/soil_depth` | environmental-fate/profile provider | converted to kg/m³ soil |
| `InitialAdults` | int / scenario | configuration or species policy | non-negative and scientifically approved |
| `InitialJuveniles` | int / scenario | configuration or species policy | non-negative and scientifically approved |
| `UseSubstance` | bool/global or scenario | composition | if true, `conc.txt` must exist |
| `UseSublethalEffects` | bool/global | scientific configuration | report and lock value |
| `DeathModel` | string/global | scientific configuration | approved GUTS option |
| `RandomSeed` | int/global or scenario | xLandscape | converted into deterministic child seeds |
| `Replicates` | int/global or scenario | statistical design | must satisfy approved nested-MC policy |
| `TimeoutSeconds` | int/global | operational configuration | positive and environment-specific |

### 12.3 Proposed xLandscape output contract

| Output | Content | Units / dimensions | Consumer |
| --- | --- | --- | --- |
| `Dates` | simulation/output dates | date, time | analysis |
| `PopulationTotal` | total worms by day and replicate | individuals or individuals/m² | risk/analysis |
| `PopulationAdults` | adult worms by day and replicate | individuals or individuals/m² | risk/analysis |
| `PopulationJuveniles` | juvenile worms by day and replicate | individuals or individuals/m² | risk/analysis |
| `PopulationMean` and optional quantiles | aggregate across FORESEE replicates | same as source metric | RiskAnalysis |
| `TreatmentControlRatio` | explicit treatment/control or configured relative effect | unitless | risk endpoint |
| `RunDiagnostics` | model/runtime versions, options, seeds, input hashes, duration, warnings | metadata | audit and debugging |
| `SpatialRepresentativeIds` | patch/field/scenario identity and selection weight | identifiers and fractions | landscape aggregation |

The project must decide whether xLandscape stores all individual replicates or only aggregates. The recommended baseline stores replicate-level compact outputs and documented aggregates when storage permits, so later statistical analysis is not forced to depend on one preselected summary.

## 13. Environmental-profile provider

This is the project’s main scientific-technical dependency.

### 13.1 Minimum provider contract

The provider must supply:

- one or more geographically identified representative patches/scenarios;
- daily values from the same start and end dates;
- 100 depth layers for 0–100 cm at 1-cm resolution;
- a documented depth convention, with 0–1 cm as the first layer unless a reviewed convention says otherwise;
- volumetric moisture, not gravimetric moisture unless converted;
- soil temperature;
- concentration in soil-volume basis or enough information to derive it;
- constant OM fraction and bulk-density layers;
- explicit values and provenance for missing/filled/aggregated intervals.

### 13.2 Current exposure-chain gap

`RunOffPrzm` currently supports runoff exposure, and the existing `DepositionToPecSoil` path applies a uniform mixing depth. This is not equivalent to a daily 1-cm, 1-m concentration profile. Air temperature in the weather dataset is also not a substitute for soil temperature.

The provider decision should compare:

| Option | Strength | Main risk/cost |
| --- | --- | --- |
| Expose daily depth profiles from PRZM machinery | Reuses the existing configured fate context | Output may not exist or may require a wrapper/model change |
| Couple a suitable FOCUS/PEARL-like soil profile model | Closest to the publication’s validation pathway | New external model dependency, licence, data and deployment |
| Build an xLandscape profile adapter over existing soil/fate outputs | Strong repository control | Requires documented scientific approximations and validation |
| Require externally supplied profiles for MVP only | Fast and transparent technical spike | Not a complete new-scenario production integration |

Option 4 is appropriate for the MVP spike. The project must select one of Options 1–3 for production use.

### 13.3 Required conversion checks

The provider and component boundary must document:

- source concentration basis: mass per dry soil mass, soil pore water, wet soil, soil volume or areal deposition;
- conversion from `g/ha` to concentration using area, layer thickness and bulk density where scientifically valid;
- horizontal-to-vertical mapping and whether the source represents a field, margin, habitat or deposition cell;
- depth order, date order and interpolation;
- treatment/control alignment;
- treatment absence versus a true zero-concentration profile;
- transformation-product handling, if any;
- accumulation with spray drift, runoff, or multiple applications.

## 14. Spatial and stochastic design

### 14.1 Spatial representation

FORESEE simulates a local soil transect/world with individuals. It is not a landscape-wide PDE or a native raster model. The production design should therefore select representative simulation units:

- field/habitat soil classes;
- exposure quantiles or risk-relevant patches;
- edge-distance or land-use strata;
- selected geometries with known selection probabilities;
- explicit paired locations for treatment and control.

Each selected FORESEE run must retain geometry identity and selection weights. A blanket random patch and a maximum-exposure patch answer different questions and must not be combined without a stated estimator.

### 14.2 Random seed hierarchy

The project should adopt a reproducible hierarchy:

```text
xLandscape experiment/master seed
  -> Monte Carlo run seed
      -> spatial/scenario selection seed
      -> FORESEE replicate seed
          -> treatment/control linked or independent seed by design
```

The seed algorithm, integer ranges and common-random-number use must be documented and unit-tested. A FORESEE treatment/control pair should normally share an appropriate environmental structure and, if scientifically approved, use a paired seed design to reduce variance; this cannot be assumed without model review.

### 14.3 Replication policy

Do not multiply xLandscape MC replicates and FORESEE stochastic replicates blindly. Before Phase 3, define:

- what uncertainty xLandscape MC represents;
- what stochasticity FORESEE represents;
- the target population/effect estimator;
- the minimum replicate count for stable target metrics;
- whether replicate means, quantiles or all values enter RiskAnalysis;
- computational budget and early-stopping prohibition.

## 15. Runtime and operational design

### 15.1 Headless launch contract

The launch layer must:

- use an explicitly pinned NetLogo 6.3-compatible runtime and Java environment;
- set the model working directory correctly;
- avoid GUI dialogs by using the upstream `no-user-dialogues` mechanism;
- use a named BehaviorSpace experiment or a small reviewed machine-output procedure;
- pass absolute/portable-safe paths;
- configure stdout/stderr capture;
- set a per-run timeout;
- terminate only the known process tree on timeout;
- check the process exit code;
- check output completeness, not only process termination;
- fail with retained diagnostics when any required result or file is absent.

### 15.2 Reproducibility manifest

Every accepted run should record at minimum:

- xOffFieldSoilRisk revision;
- FORESEE commit and model-file hash;
- NetLogo, Java and operating-system versions;
- species and toxicity file hashes;
- input profile hashes and schema version;
- component and composition configuration;
- all seeds and replicate identifiers;
- relevant upstream options (`substance`, sublethal effects, death model);
- elapsed time and output hash.

### 15.3 Cleanup and concurrency

- One unique processing directory per MC run, component and scenario.
- Atomic writes for final outputs/manifests.
- No shared mutable scenario directories during parallel MC runs.
- Bounded retained stdout/diagnostics.
- Deterministic cleanup after successful runs; retain diagnostics after failure.
- No broad process-name termination; only process handles owned by the component.

## 16. Work packages and tasks

### WP0 — Governance, spike and architecture (32 / 48 / 64 h)

**Tasks**

1. Obtain or document an explicit decision on upstream use and redistribution rights.
2. Pin the FORESEE revision and runtime stack.
3. Run the existing Ernst2021 BehaviorSpace experiment headlessly on Windows.
4. Measure runtime, output shape and storage for one representative species/treatment.
5. Agree Component boundaries with the xLandscape maintainer.
6. Decide the profile-provider route and spatial unit.
7. Record G0 and G1 evidence.

**Acceptance:** The approved model can be run reproducibly, the output schema is known, and there is an explicit stop/go rights decision.

### WP1 — Interface and file-contract design (36 / 52 / 72 h)

**Tasks**

1. Define typed xLandscape inputs and outputs.
2. Freeze units, scales, geometry identity, date and depth axes.
3. Define supported species/compound pairs.
4. Define versioned species/toxicity file inventory and checksums.
5. Build golden `ini/calendar/OM/rho/theta/temp/conc` fixtures.
6. Define output and provenance schemas.
7. Review the contract with FORESEE and fate specialists.

**Acceptance:** All fields have a single owner, unit, shape, provider, version and validation rule.

### WP2 — FORESEE adapter Component (72 / 104 / 152 h)

**Tasks**

1. Implement component configuration, inputs and outputs.
2. Validate runtime, files, dates, dimensions, ranges and hashes.
3. Materialise FORESEE directories and text files.
4. Generate NetLogo/BehaviorSpace commands.
5. Add timeout, exit-code, output-completeness and diagnostic handling.
6. Parse population CSV.
7. Store replicate and aggregate values.
8. Generate a provenance manifest.
9. Add deterministic cleanup and failure retention.
10. Add one composition fixture and sample `xrun` scenario.

**Acceptance:** A supplied-profile fixture runs twice reproducibly, writes the expected X3dfStore datasets and fails correctly for every required invalid-input test.

### WP3 — Production soil-profile provider (80 / 120 / 176 h)

**Tasks**

1. Select production profile source and document the scientific mapping.
2. Determine whether required profiles are already generated by an existing fate model.
3. Implement or wrap extraction of daily soil concentration, moisture and temperature.
4. Interpolate/resample to 100 × 1-cm layers under a reviewed policy.
5. Align dates, applications and profile generation.
6. Convert units using the correct soil/bulk-density basis.
7. Preserve geometry/patch identity.
8. Add provider mass-balance, continuity and round-trip tests.
9. Benchmark at least one analytical/synthetic profile and one real scenario.

**Acceptance:** A new xOffField scenario produces complete profiles that reconcile to source mass and units without hidden interpolation or fallback.

### WP4 — Landscape, output and Monte Carlo coupling (48 / 72 / 104 h)

**Tasks**

1. Insert `Foresee` in the composition after the profile provider.
2. Define representative patch/field selection and weights.
3. Implement deterministic seed hierarchy and replicate identity.
4. Decide paired treatment/control common-random-number policy.
5. Propagate geometry and provenance to output.
6. Define daily, summary and relative-effect outputs.
7. Integrate with RiskAnalysis without overwriting existing endpoints.
8. Test parallel MC directory isolation and stored-data reuse.

**Acceptance:** A multi-MC fixture is reproducible, spatially traceable and produces no file/seed collisions.

### WP5 — Tests, benchmark and performance (64 / 96 / 136 h)

**Tasks**

1. Unit tests for every transformation and parser.
2. Negative tests for missing/invalid files, dates, units, ranges, runtime and options.
3. Golden fixture tests for the upstream text formats.
4. Compare one upstream no-treatment and treatment scenario.
5. Test result stability across repeated runs with fixed seeds.
6. Measure runtime and disk for increasing days, patches and replicates.
7. Test one relevant xOffField real-world scenario.
8. Profile the dominant wall-clock and storage costs.
9. Define workload caps, batching and retention.
10. Record benchmark variance and acceptable tolerance.

**Acceptance:** Technical reproducibility and upstream benchmark tolerances are met; throughput and storage are accepted by the project owner.

### WP6 — Operationalisation, documentation and handover (24 / 40 / 56 h)

**Tasks**

1. Package runtime or document its controlled installation.
2. Add configuration and troubleshooting documentation.
3. Document supported combinations and exclusions.
4. Add model provenance and release checklist.
5. Add observer/report examples and a minimal xrun sample.
6. Conduct maintainer handover and failure-mode review.
7. Create the release-readiness decision record.

**Acceptance:** A maintainer can run the supported sample, interpret errors and state the model’s limits without consulting the original implementer.

## 17. Verification and acceptance matrix

| Test class | Required evidence | Pass condition |
| --- | --- | --- |
| Rights/runtime | recorded approval and pinned hashes | package can legally and reliably be used as agreed |
| Runtime smoke | NetLogo headless fixture | correct version, clean exit, expected CSV |
| File-contract | golden FORESEE inputs | byte/schema-equivalent values and unambiguous axes |
| Unit conversion | analytical OM, density, moisture, temperature and concentration cases | tolerances documented and round trips hold |
| Date alignment | leap year, one missing day, unequal endpoint tests | valid input passes; invalid input fails visibly |
| Depth alignment | reversal, 1-cm, coarse-profile resampling | expected physical depth is preserved |
| Missing concentration | `substance=true` without `conc.txt` | hard failure |
| True no-substance control | `substance=false` with approved config | zero-treatment path succeeds without hidden exposure |
| Fixed-seed repeat | identical configuration twice | required outputs match within defined stochastic/format tolerance |
| Different-seed repeat | approved seed change | replicate identity and expected variability are recorded |
| Process failure | runtime, input, timeout, no-output and partial-output cases | component fails clearly and retains diagnostics |
| Upstream benchmark | supplied Ernst2021 species case | accepted numerical/population-pattern tolerance |
| xLandscape composition | end-to-end representative sample | all links, scales and metadata present |
| Parallel MC | concurrent runs | no shared-directory, seed or output collision |
| Performance | agreed representative workload | accepted time and storage budget |
| Auditability | provenance manifest and rerun | same input/configuration can be identified and reproduced |

## 18. Scientific validation strategy

Separate four evidence levels:

| Level | Claim | Required evidence |
| --- | --- | --- |
| L1 — Technical | files run, units and dimensions are preserved | automated fixtures and process tests |
| L2 — Upstream reproduction | xLandscape wrapper reproduces an upstream benchmark | pinned inputs and accepted population-result tolerance |
| L3 — xOffField integration | xLandscape-supplied profiles drive the model consistently | scenario benchmarks, mass balance and sensitivity |
| L4 — Field applicability | the complete exposure-to-effect chain predicts independent observations | separately designed field or study validation |

The proposed implementation project reaches L1 and L2, with an initial L3 benchmark where data exist. It does not automatically reach L4.

### 18.1 Minimum benchmark set

1. Upstream no-treatment control.
2. Upstream carbendazim treatment used in the publication/Ernst2021 experiment.
3. At least one species-specific xOffField scenario and, if feasible, both anecic and endogeic cases.
4. A synthetic zero-concentration profile and a synthetic high-concentration profile.
5. A date/depth fixture designed to expose ordering mistakes.
6. A runtime failure and timeout fixture.

### 18.2 Claims that must be avoided

- “Validated xOffField soil-organism risk model” based only on a successful technical run.
- “FORESEE is valid for compound X” without approved species/toxicity parameterisation and relevant evidence.
- “Landscape population effect” when only a small set of representative patches was simulated, unless the estimator is stated.
- “No effect” when treatment data are missing or the upstream model silently ran without concentration.

## 19. Detailed estimate notes

### 19.1 MVP estimate

| Item | Best | Base | Worst | Included assumption |
| --- | ---: | ---: | ---: | --- |
| Rights/runtime spike and contract | 56 | 80 | 112 | supplied model and rights decision |
| Wrapper and file materialisation | 80 | 112 | 160 | one species and one compound mapping |
| Store/output coupling | 40 | 56 | 80 | one representative spatial unit |
| Tests/benchmark | 56 | 64 | 88 | one upstream treatment/control pair |
| Docs/handover | 28 | 24 | 24 | concise maintainer package |
| **MVP total** | **260** | **336** | **464** | profile provider supplied/approved |

The table contains planned allocation rather than a promise of 24 hours for handover in all scenarios. Remaining base contingency is absorbed within interface and benchmark tasks.

### 19.2 Production baseline estimate

The full **356 / 532 / 760-hour** range in Section 7 includes:

- all MVP work;
- selection and integration of a production profile provider;
- spatial selection and weights;
- two or more profile scenarios and supported option combinations;
- parallel-MC and process hardening;
- representative-workload performance testing;
- provenance and release controls.

### 19.3 Optional native-port scenario

A full FORESEE NetLogo-to-Python port is **not estimated as part of this baseline**. A planning allowance only would be at least **640–1,400 additional xLandscape/model-development hours**, followed by separate science-equivalence review. A more reliable estimate requires a complete code/process inventory and a decision on which GUI/analysis functions are in scope. The wrapper-first spike also provides data for deciding whether a port is ever justified.

## 20. Dependencies and responsibilities

| Dependency | Owner | Needed by |
| --- | --- | --- |
| Use/redistribution decision | repository owner/sponsor | G0 |
| Pinned FORESEE model and runtime | xLandscape expert + owner | G0 |
| Species/toxicity file approval | FORESEE/ecotoxicology specialist | G1 |
| Daily 100-layer provider | fate/soil modeller + xLandscape expert | G2 |
| Concentration-unit basis decision | fate modeller | G2 |
| Spatial estimator and selection rule | landscape/risk modelling team | G2 |
| Monte Carlo design | statistician + model owners | G3 |
| Benchmark acceptance tolerance | FORESEE scientific owner | G4 |
| Supported deployment environment | DevOps/IT + owner | G4 |

## 21. Deliverables

1. Architecture decision record and rights/governance record.
2. Versioned FORESEE input/output schema.
3. `Foresee` xLandscape Component and sample composition configuration.
4. Optional `ForeseeSoilProfile` provider or external-provider adapter.
5. Pinned model/runtime package definition.
6. Unit/depth/date conversion test suite.
7. Upstream BehaviorSpace benchmark fixtures and accepted results.
8. Seed/replicate and spatial-selection documentation.
9. Performance and storage report.
10. Operational/user documentation, limitations and supported combinations.
11. Release decision and deferred-options register.

No item in this deliverable list has been implemented as part of the planning task.

## 22. Go / no-go checklist

### Go only if

- [ ] rights to use, package and redistribute the required model/data are clear;
- [ ] NetLogo 6.3-compatible execution is repeatable in the target Windows environment;
- [ ] the selected FORESEE revision runs headlessly;
- [ ] a complete daily 100-layer environment can be supplied;
- [ ] concentration can be derived and mass-balanced on an approved soil basis;
- [ ] species and compound parameter sets are approved;
- [ ] the spatial estimator and Monte Carlo hierarchy are agreed;
- [ ] performance is acceptable for representative workloads;
- [ ] upstream benchmark results are reproduced within agreed tolerances.

### Stop or re-scope if

- [ ] the rights decision is unresolved;
- [ ] profiles would be invented through unreviewed assumptions;
- [ ] a required compound/species parameterisation is unavailable;
- [ ] silent no-substance operation remains possible;
- [ ] the project requires per-cell simulation but cannot meet the approved runtime budget;
- [ ] only technical success is available and it is being presented as field validation.

## 23. References and evidence reviewed

1. Ernst, B. et al. (publication supplied with the task), *FORESEE: A mechanistic framework for integrating exposure, behaviour and effects of soil organisms*.
2. FORESEE-netlogo, `FORESEE-e`, commit `2ab920b92c6e8da537c51e82e99345d1fe918785`, notably `FullModel_GUI.nlogo`, `README.md`, `Manual_FORESEE.docx`, `NecessaryDatasets.xlsx`, and the embedded BehaviorSpace experiments: <https://github.com/FORESEE-netlogo/FORESEE-e/tree/2ab920b92c6e8da537c51e82e99345d1fe918785>.
3. xOffFieldSoilRisk `model/variant/mc.xml`, which defines the present composition and `X3dfStore`.
4. xOffFieldSoilRisk `model/core/base/Component.py`, `Input.py`, `Output.py`, `MCRun.py`, and `functions.py`, which define component and execution contracts.
5. xOffFieldSoilRisk `model/variant/RunOffPrzm/RunOffPrzm.py`, used as the closest external-model wrapper precedent.
6. xOffFieldSoilRisk `model/variant/XSprayDrift/SprayDrift.py`, used as an additional external-model and intermediate-data precedent.

---

## Appendix A — Minimum Phase 0 spike script

1. Pin and hash the FORESEE source and required files.
2. Install or stage an approved NetLogo runtime on the target Windows environment.
3. Execute a single upstream scenario interactively/headlessly and capture the runtime log.
4. Execute a fixed-seed BehaviorSpace experiment twice.
5. Compare dates, replicate counts and numerical output fields.
6. Inspect all output columns required for population endpoints.
7. Delete `conc.txt` while `substance=true` and verify the selected guard prevents a silent control run.
8. Create one synthetic depth/date profile and confirm list orientation.
9. Measure runtime and result-file size.
10. Write the G0 decision record, including the rights decision and any remaining unknowns.

## Appendix B — Estimate confidence

| Estimate band | Confidence | Main uncertainty captured |
| --- | --- | --- |
| MVP best | low-medium | supplied profiles, no upstream code change, one supported pair |
| MVP base | medium | normal adapter friction and one benchmark iteration |
| MVP worst | medium | runtime/path quirks, parser iteration, stricter validation |
| Production best | low | existing provider output closely matches FORESEE contract |
| Production base | low-medium | one new adapter/provider path and normal scientific review |
| Production worst | medium | profile provider must be built/modified, difficult benchmark or performance rework |

The estimate should be refreshed after Phase 0 and again after the first profile-provider benchmark. No implementation has been inferred from this estimate alone.
