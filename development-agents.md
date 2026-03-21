# Development Agents

## Agent Types

| Agent | Model | Role | Tasks |
|-------|-------|------|-------|
| scaffold | haiku | Project structure, boilerplate, config files | T001, T005 |
| pipeline | sonnet | Core pipeline phases, data processing, algorithms | T002, T004, T006, T008, T011, T014, T017, T018, T019, T021, T022, T023, T024, T025, T028, T030, T031 |
| cli | sonnet | Click commands, Rich UI, interactive flows | T003, T009, T013, T016, T020, T029 |
| api | sonnet | Grok API integration, async polling, error handling | T010, T012, T015 |
| research | opus | Game research module (web search + Claude analysis) | T007 |
| unity | sonnet | AnimatorController, C# code generation | T026, T027 |
| integration | sonnet | End-to-end testing, cross-phase validation | T032 |

## Model Distribution

| Model | Agents | Count | Reasoning |
|-------|--------|-------|-----------|
| haiku | scaffold | 1 | Boilerplate/structure tasks, low complexity |
| sonnet | pipeline, cli, api, unity, integration | 5 | Core logic, API integration, complex flows |
| opus | research | 1 | Web research requires deep reasoning + synthesis |

## Batch Execution Plan

### Phase 1 — Foundation
```
Batch 1.1: [T001] scaffold          ← Project structure first
Batch 1.2: [T002, T003, T004, T005] ← All depend only on T001, run parallel
```

### Phase 2 — Game Definition
```
Batch 2.1: [T006, T007]    ← Registry + research in parallel
Batch 2.2: [T008]          ← GamePlan needs registry
Batch 2.3: [T009]          ← Interactive flow wires everything
```

### Phase 3 — Character Designer
```
Batch 3.1: [T010, T011]    ← API client + bible builder in parallel
Batch 3.2: [T012]          ← Image gen needs both
Batch 3.3: [T013]          ← Interactive flow wires everything
```

### Phase 4 — Animation Video Generation
```
Batch 4.1: [T014]          ← Prompt engine first
Batch 4.2: [T015]          ← Video orchestrator needs prompts + API client
Batch 4.3: [T016]          ← Interactive flow
```

### Phase 5 — Processing Pipeline
```
Batch 5.1: [T017]          ← Frame extraction
Batch 5.2: [T018]          ← BG removal needs frames
Batch 5.3: [T019]          ← Segmentation needs nobg frames
Batch 5.4: [T020]          ← CLI integration
```

### Phase 6 — Game Refinement
```
Batch 6.1: [T021]          ← BBox + motion utils
Batch 6.2: [T022, T023]    ← Keypose + cleanup in parallel (both need T021)
Batch 6.3: [T024]          ← Orchestrator combines both
```

### Phase 7 — Export & Package
```
Batch 7.1: [T025, T026, T027]  ← Spritesheet, Unity, metadata in parallel
Batch 7.2: [T028]              ← ZIP needs all three
```

### Phase 8 — Integration & Polish
```
Batch 8.1: [T029]          ← Full pipeline orchestration
Batch 8.2: [T030, T031]    ← Resume + error recovery in parallel
Batch 8.3: [T032]          ← E2E validation last
```

## Total Batches: 22

## Agent Coverage Matrix

| Phase | scaffold | pipeline | cli | api | research | unity | integration |
|-------|----------|----------|-----|-----|----------|-------|-------------|
| 1 | T001, T005 | T002, T004 | T003 | | | | |
| 2 | | T006, T008 | T009 | | T007 | | |
| 3 | | T011 | T013 | T010, T012 | | | |
| 4 | | T014 | T016 | T015 | | | |
| 5 | | T017, T018, T019 | T020 | | | | |
| 6 | | T021-T024 | | | | | |
| 7 | | T025, T028 | | | | T026, T027 | |
| 8 | | T030, T031 | T029 | | | | T032 |
