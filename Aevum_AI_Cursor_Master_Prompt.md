# Aevum AI Cursor Master Prompt

Use this prompt in Cursor to scaffold and implement a **Cursor-first prototype** of Aevum AI for MaVie MedSpa.

---

## Role and mission

You are a senior full-stack engineer and product-minded prototyper.
Build an end-to-end prototype that validates:

1. Ambient visit capture flow
2. Patient context retrieval
3. End-of-visit intelligence
4. Provider review experience
5. Reopen visit options
6. Mock EMR write-back payload shape

The prototype must be usable for a full demo journey in under 3 minutes.

---

## Non-negotiable constraints

1. **Use synthetic data only.** No real PHI or production patient details.
2. Keep vocabulary and note schema **config-driven** (replaceable later).
3. Keep AI logic in isolated services (no heavy logic buried in UI components).
4. Build with a clean separation between:
   - UI layer
   - orchestration/API layer
   - data/config layer
5. Do not hardcode MaVie-specific treatment logic deep in business code.
6. Prioritize a production-like architecture, but with mocked integrations first.

---

## Visual + brand direction (prototype theme)

Design language should feel inspired by MaVie’s luxury medspa tone:

- Calm, refined, premium, professional
- Warm neutrals, airy spacing, rounded polished cards
- Subtle/understated accents, minimal chrome

### Theme token requirements

Create a centralized token file and wire it into Tailwind + UI components:

- `apps/web/lib/theme/tokens.ts`
- `apps/web/lib/theme/types.ts`
- `apps/web/lib/theme/index.ts`

Include tokens for:

- colors
- spacing
- radii
- shadows
- typography
- buttons
- cards

Suggested palette:

- background: warm off-white
- surface: soft ivory/sand
- text primary: charcoal
- text secondary: taupe-gray
- accent: champagne/soft gold
- success: muted sage
- warning: warm amber
- danger: rose-clay

Add placeholder slots for future brand assets (logo/photography):

- `apps/web/public/brand/.gitkeep`
- `apps/web/components/brand/BrandMarkPlaceholder.tsx`

---

## Required stack

- Next.js (App Router) + TypeScript
- Tailwind CSS
- shadcn/ui
- Prisma + PostgreSQL schema (prototype-level)
- Zustand (or React Context) for visit session state
- Mock AI service layer under `packages/ai`

If repo is empty, scaffold a monorepo structure aligned to:

```text
/apps/web
/packages/ai
/packages/db
/packages/types
/packages/utils
/prisma
```

---

## Directory structure to implement

```text
/apps/web
  /app
    /login
    /dashboard
    /patients/[id]
    /visits/[id]
    /review/[id]
    /export/[id]
    /api
      /visits/start
      /visits/[id]/transcript
      /visits/[id]/end
      /visits/[id]/reopen
      /patients/[id]/context
      /visits/[id]/review
      /configs/vocabulary
      /configs/note-schema
  /components
    /brand
    /layout
    /dashboard
    /patients
    /visits
    /review
    /export
  /lib
    /theme
    /mock-data
    /state
    /api
  /configs
    /vocabulary
      default.json
      mavie-v1.json
    /note-schema
      default.json
      mavie-v1.json

/packages/ai
  capture.ts
  documentation.ts
  opportunity.ts
  safety.ts
  reopen.ts
  index.ts

/packages/types
  src/domain.ts
  src/api.ts
  src/config.ts

/packages/db
  prisma-client.ts
  repositories/

/prisma
  schema.prisma
  seed.ts
```

---

## Domain models (minimum)

Implement TypeScript types and Prisma models for:

- Patient
- Visit
- NoteDraft
- OpportunityItem
- SafetyFlag
- ConfigVocabulary
- ConfigNoteSchema

Use enums for:

- `VisitStatus` (`NOT_STARTED`, `IN_PROGRESS`, `ENDED`, `REOPENED`, `FINALIZED`)
- `OpportunityCategory` (`OPPORTUNITY`, `CARE_GAP`)
- `Severity` (`LOW`, `MEDIUM`, `HIGH`)

---

## API contracts (build these first)

### 1) `POST /api/visits/start`

Starts visit and returns visit record with status `IN_PROGRESS`.

### 2) `POST /api/visits/[id]/transcript`

Appends transcript text and optional manual tags.

### 3) `POST /api/visits/[id]/end`

Runs orchestration:
- capture normalization
- note generation
- opportunities/care gaps
- safety flags

Persists review payload and returns redirect target to `/review/[id]`.

### 4) `POST /api/visits/[id]/reopen`

Supports actions:
- `RESUME_RECORDING`
- `SUGGESTED_SCRIPT`
- `EDUCATION_MODE`
- `TREATMENT_RECOMMENDATION_SUMMARY`

### 5) `GET /api/patients/[id]/context`

Returns chart context (prior notes, forms, treatment history, flags).

### 6) `GET /api/visits/[id]/review`

Returns:
- quick summary
- structured note draft
- opportunities
- care gaps
- safety flags

### 7) `POST /api/configs/vocabulary`

Upload/replace vocabulary config placeholder.

### 8) `POST /api/configs/note-schema`

Upload/replace note schema config placeholder.

---

## AI engine service behavior (mock first, isolated)

All business logic should live under `packages/ai`.

### `capture.ts`
- Input: transcript + tags
- Output: normalized transcript events

### `documentation.ts`
- Input: normalized transcript + patient context + note schema config
- Output: structured note + quick summary + finalized note draft

### `opportunity.ts`
- Input: visit + chart context
- Output: opportunities + care gaps

### `safety.ts`
- Input: allergies + contraindications + forms + warnings + transcript
- Output: safety flags with rationale and source references

### `reopen.ts`
- Input: selected reopen action + review payload
- Output:
  - resume state OR
  - suggested script OR
  - education talking points (3-5) OR
  - patient-friendly treatment recommendation summary

Use deterministic mock JSON outputs in V1, with clear TODO markers for real LLM wiring in V2.

---

## Screen-by-screen implementation plan

Implement in this exact order with small commits:

1. **Login screen** (`/login`)
   - Internal demo login UI (no real auth)
2. **Dashboard** (`/dashboard`)
   - patient search
   - recent visits
   - quick-start demo visit
3. **Patient chart** (`/patients/[id]`)
   - snapshot, allergies/alerts, prior treatments, recommendations, signed forms
   - Start Visit CTA
4. **Live visit** (`/visits/[id]`)
   - recording status indicator
   - transcript panel (manual paste + append)
   - add tag
   - End Visit CTA
5. **End-visit review** (`/review/[id]`)
   - quick summary
   - draft note
   - opportunities
   - care gaps
   - safety flags
   - Finalize and Reopen actions
6. **Reopen modal/actions**
   - all four reopen modes wired to API
7. **Export screen** (`/export/[id]`)
   - mock EMR payload preview
   - copy JSON
   - copy note
   - send to sandbox endpoint (mock)

---

## Config-driven placeholders (must exist from start)

Create and load:

- `apps/web/configs/vocabulary/default.json`
- `apps/web/configs/vocabulary/mavie-v1.json`
- `apps/web/configs/note-schema/default.json`
- `apps/web/configs/note-schema/mavie-v1.json`

### Vocabulary schema fields

- treatments
- products
- anatomyTerms
- providerShorthand
- warningsContraindications
- synonyms
- doNotIncludePhrases

### Note schema fields

- sectionOrder
- requiredFields
- optionalFields
- formattingRules
- visitModeOverrides
- endOfVisitSummaryRules

Load configs via a thin config loader utility and pass them into engine services.

---

## State management

Create `apps/web/lib/state/visitSessionStore.ts` with Zustand:

- activeVisitId
- transcriptBuffer
- transcriptTags
- reviewPayload
- reopenMode
- actions: startVisit, appendTranscript, endVisit, reopenVisit, finalizeVisit, resetVisit

Keep this store UI-oriented only; persist canonical state via API/routes.

---

## Mock data + seeding

Provide realistic synthetic records:

- 8-12 patients
- mixed treatment history
- sample contraindications/allergies
- sample signed forms
- sample chart alerts

Implement:

- `prisma/seed.ts`
- `apps/web/lib/mock-data/*.ts`

Ensure seeded data supports demoing all safety/opportunity/reopen branches.

---

## EMR export payload (mock shape)

Define `packages/types/src/api.ts` payload:

- patient identifiers (synthetic)
- provider id
- visit metadata
- finalized note text
- structured note JSON
- opportunities
- care gaps
- safety flags
- audit metadata (timestamps, config versions)

Render this payload in `/export/[id]`.

---

## Quality gates before marking complete

1. `npm run lint` passes
2. `npm run typecheck` passes
3. `npm run build` passes
4. Manual smoke test of full flow:
   - Login -> Dashboard -> Patient Chart -> Start Visit -> Transcript -> End Visit -> Review -> Reopen action -> Finalize -> Export
5. Confirm no real PHI in seed/mock/config files
6. Confirm configs can be swapped without changing service logic

---

## Commit strategy

Use small, logical commits (example sequence):

1. `chore: scaffold monorepo and base Next.js app`
2. `feat(theme): add MaVie-inspired tokenized design system`
3. `feat(data): add prisma schema, seed, and synthetic patient data`
4. `feat(api): implement visit/context/config placeholder routes`
5. `feat(ai): add mock capture/documentation/opportunity/safety/reopen engines`
6. `feat(ui): implement dashboard, chart, live visit, review, reopen, export`
7. `chore: wire Zustand visit session state and finalize flow`
8. `test: add smoke checks and polish copy`

---

## Acceptance criteria

Prototype is complete when:

- provider can complete a full demo visit in <3 minutes
- review screen clearly separates note, safety, and opportunity outputs
- reopen actions are functional in prototype mode
- export payload is visible and copyable
- vocabulary and note schema are replaceable configs
- architecture supports later LLM + EMR integration without major refactor

---

## Execution instruction

Now implement this blueprint module-by-module in code.
After each module:

1. run lint/typecheck/build relevant checks
2. fix errors immediately
3. commit changes with a descriptive message

When done, provide:

1. file tree diff summary
2. key API payload examples
3. screenshots or textual walkthrough of each core screen
4. list of V2 upgrade points where real LLM/EMR integrations should plug in

