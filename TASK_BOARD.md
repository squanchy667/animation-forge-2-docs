# AnimationForge v2 — Task Board

## Task Lifecycle

`PENDING` → `IN_PROGRESS` → `IN_REVIEW` → `DONE`
`BLOCKED` (waiting on dependency)

---

## Phase 1 — Foundation

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T001 | Project Scaffold | PENDING | — | T002-T005 | Medium | scaffold |
| T002 | Session Manager | PENDING | T001 | T009, T013, T016, T030 | Medium | pipeline |
| T003 | CLI Skeleton | PENDING | T001 | T009, T013, T016, T020, T029 | Medium | cli |
| T004 | Configuration System | PENDING | T001 | T006, T024, T025 | High | pipeline |
| T005 | Rich UI Utilities | PENDING | T001 | T009, T013, T016, T020 | Low | scaffold |

**Token Budget**: 12K per agent | **Handoff Overhead**: 0K (first phase)
**Parallel Groups**: [T001] → [T002, T003, T004, T005]

---

## Phase 2 — Game Definition

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T006 | Game Type Registry | PENDING | T004 | T008, T014 | Medium | pipeline |
| T007 | Game Research Module | PENDING | T001 | T009 | High | research |
| T008 | GamePlan Schema & Generator | PENDING | T006 | T009, T014, T017 | High | pipeline |
| T009 | Game Definition Interactive Flow | PENDING | T002, T003, T005, T007, T008 | T013 | Medium | cli |

**Token Budget**: 12K per agent | **Handoff Overhead**: 1K
**Parallel Groups**: [T006, T007] → [T008] → [T009]

---

## Phase 3 — Character Designer

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T010 | Grok API Client | PENDING | T001 | T012, T015 | High | api |
| T011 | Character Bible Builder | PENDING | T001 | T012, T013 | Medium | pipeline |
| T012 | Reference Image Generator | PENDING | T010, T011 | T013, T015 | High | api |
| T013 | Character Designer Interactive Flow | PENDING | T002, T003, T005, T009, T011, T012 | T016 | Medium | cli |

**Token Budget**: 12K per agent | **Handoff Overhead**: 2K
**Parallel Groups**: [T010, T011] → [T012] → [T013]

---

## Phase 4 — Animation Video Generation

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T014 | Animation Prompt Engine | PENDING | T006, T008 | T015 | High | pipeline |
| T015 | Video Generation Orchestrator | PENDING | T010, T014 | T016 | High | api |
| T016 | Video Generation Interactive Flow | PENDING | T002, T003, T005, T013, T015 | T017 | Medium | cli |

**Token Budget**: 12K per agent | **Handoff Overhead**: 3K
**Parallel Groups**: [T014] → [T015] → [T016]

---

## Phase 5 — Processing Pipeline

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T017 | Frame Extraction | PENDING | T008, T016 | T018 | Medium | pipeline |
| T018 | Background Removal + 3-Layer Cleanup | PENDING | T017 | T019 | High | pipeline |
| T019 | Segmentation | PENDING | T018 | T021 | Medium | pipeline |
| T020 | Pipeline Phase Integration | PENDING | T003, T005, T017, T018, T019 | T029 | Medium | cli |

**Token Budget**: 12K per agent | **Handoff Overhead**: 4K
**Parallel Groups**: [T017] → [T018] → [T019] → [T020]

---

## Phase 6 — Game Refinement

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T021 | Global BBox + Motion Analysis Utils | PENDING | T019 | T022, T023 | High | pipeline |
| T022 | Motion-Aware Keypose Selection | PENDING | T021 | T024 | High | pipeline |
| T023 | Per-Frame Cleanup Pipeline | PENDING | T021 | T024 | High | pipeline |
| T024 | Refinement Orchestrator + Profiles | PENDING | T004, T022, T023 | T025, T029 | High | pipeline |

**Token Budget**: 12K per agent | **Handoff Overhead**: 5K
**Parallel Groups**: [T021] → [T022, T023] → [T024]

---

## Phase 7 — Export & Package

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T025 | Spritesheet Packer | PENDING | T004, T024 | T028 | Medium | pipeline |
| T026 | Unity AnimatorController + C# Export | PENDING | T001 | T028 | Medium | unity |
| T027 | Metadata + Import Guide Generator | PENDING | T001 | T028 | Low | unity |
| T028 | ZIP Package Assembly | PENDING | T025, T026, T027 | T029 | Low | pipeline |

**Token Budget**: 12K per agent | **Handoff Overhead**: 6K
**Parallel Groups**: [T025, T026, T027] → [T028]

---

## Phase 8 — Integration & Polish

| Task | Name | Status | Depends On | Blocks | Complexity | Agent |
|------|------|--------|------------|--------|------------|-------|
| T029 | Full Pipeline Orchestration | PENDING | T003, T020, T024, T028 | T032 | High | cli |
| T030 | Resume/Interrupt Support | PENDING | T002, T029 | T032 | Medium | pipeline |
| T031 | Error Recovery + Non-Fatal Behavior | PENDING | T029 | T032 | Medium | pipeline |
| T032 | End-to-End Validation | PENDING | T029, T030, T031 | — | High | integration |

**Token Budget**: 12K per agent | **Handoff Overhead**: 7K
**Parallel Groups**: [T029] → [T030, T031] → [T032]

---

## Summary

| Phase | Theme | Tasks | High | Medium | Low | Est. Tokens |
|-------|-------|-------|------|--------|-----|-------------|
| 1 | Foundation | 5 | 1 | 3 | 1 | 35K |
| 2 | Game Definition | 4 | 2 | 2 | 0 | 38K |
| 3 | Character Designer | 4 | 2 | 2 | 0 | 38K |
| 4 | Video Generation | 3 | 2 | 1 | 0 | 32K |
| 5 | Processing Pipeline | 4 | 1 | 3 | 0 | 34K |
| 6 | Game Refinement | 4 | 4 | 0 | 0 | 44K |
| 7 | Export & Package | 4 | 0 | 2 | 2 | 26K |
| 8 | Integration & Polish | 4 | 2 | 2 | 0 | 38K |
| **Total** | | **32** | **14** | **14** | **4** | **~285K** |

**Budget per task complexity**: Low=5K, Medium=8K, High=12K
**Handoff overhead**: +1K per previous phase
**Agent ceiling**: 15K tokens max per agent invocation
