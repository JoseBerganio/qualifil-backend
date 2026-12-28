# QUALIFIL — Lean Sprint Plan 

**Repositories:** `qualifil-backend` | `qualifil-mobile` | `qualifil-web`\
**Core Goal:** Consolidate backend logic out of `qualifil-web/server/` into `qualifil-backend`, strip hardcoded RAG/simulation stubs, rework `qualifil-web` to pure React 19 + Vite + TypeScript, deliver a modular local **RAG + Universal LLM + Rule Engine** pipeline for the **4 core programs (AICS, TUPAD, TESDA, SLP)**, and refine the existing prototype design for the January 4 update.

---

## Sprint 1A — Backend Migration & Simulation Cleanup

* **Branch:** `sprint/1a-backend-migration-cleanup` (create in `qualifil-backend`, `qualifil-web`, and `qualifil-mobile`)

### Design Decisions

* **Single Backend Source of Truth:** All database models, seeding scripts, and API logic live inside `qualifil-backend` as a single Django monolith with a minimal, modular `services/` folder. No extra helper files or unnecessary abstractions are created.
* **4 Core Programs Only:** Follow the 4 programs explicitly named in the Word doc: **AICS, TUPAD, TESDA, and SLP**. Do not migrate the extra 2 programs from `qualifil-web/server/`.
* **No Fake Fallbacks:** Hardcoded chat replies and simulated eligibility results are removed completely so real API data flows cleanly from end to end.

### Implementation (What to Add/Change, Why & How It Works)

1. **Initialize Minimal Django Project Structure in `qualifil-backend`**
   * *What to add:* Standard Django project (`config/`), Django REST Framework, `django-cors-headers`, `pgvector`, `psycopg[binary]`, `python-dotenv`, one app (`apps/programs/`), and one `services/` folder.
   * *Why:* Establishes a clean, modular backend home without creating extra boilerplate files.
   * *How it works:* Django handles HTTP routing and database migrations against Supabase PostgreSQL (`pgvector`), while `services/` keeps AI, RAG, and rule-evaluation logic isolated from request views.
2. **Prepare 4-Program Seed Data (`qualifil-backend/data/programs_seed.json`)**
   * *What to add:* A single JSON file containing public requirements for **AICS, TUPAD, TESDA, and SLP**, including each program's `name`, `description`, `benefit_summary`, `source_reference`, `criteria[]`, and `required_documents[]`.
   * *Why:* Keeps the seed dataset strictly aligned with the sprint Word doc in a portable, version-controlled file.
   * *How it works:* A Django management command (`seed_programs`) in Sprint 1B reads this JSON file and safely inserts or updates the 4 programs in Supabase.
3. **Set Up & Verify Supabase Cloud Connection**
   * *What to add:* `.env` file in `qualifil-backend` with `DATABASE_URL` pointing to your Supabase PostgreSQL project (sign up with GitHub, enable the `vector` extension in Supabase SQL Editor, and append `?sslmode=require`).
   * *Why:* Confirms the shared database is reachable and vector-ready before writing models or embeddings.
   * *How it works:* Running Django's built-in database check verifies credentials and SSL connectivity early.
4. **Remove Backend Folder from `qualifil-web`**
   * *What to change:* Delete `qualifil-web/server/`, remove the `"backend"` script from `qualifil-web/package.json`, and remove references to the old SQLite backend from local run notes.
   * *Why:* Prevents confusion over which backend is active and eliminates stray server files inside the web frontend repo.
5. **Strip Hardcoded RAG & Key-Tech Simulations**
   * *What to change:*
     * In `qualifil-mobile`, remove hardcoded chat replies in `ChatDiscoveryModal` and static `MET`/`UNMET`/`UNKNOWN` overrides in `ActionPlanScreen`.
     * In `qualifil-web`, remove simulated RAG knowledge-base status toggles (`STALE → INDEXING → CURRENT`) and hardcoded rule-simulator checks.
   * *Why:* Ensures the existing prototype screens are ready to consume real backend responses honestly.
   * *How it works:* Keep the existing screen layouts and components, replacing mock arrays with empty/loading states until Sprint 1B endpoints are wired.

### Acceptance Criteria

[ ] All backend code resides exclusively in `qualifil-backend` (`qualifil-web/server/` is deleted).
[ ] `programs_seed.json` contains **only** the 4 core programs: **AICS, TUPAD, TESDA, and SLP**.
[ ] `python manage.py check` runs without errors and connects to Supabase PostgreSQL.
[ ] Hardcoded RAG replies and simulated AI/eligibility overrides are removed from both clients.

### Possible Pushbacks

* **Supabase SSL rejection:** Free-tier Supabase instances may reject non-SSL database connections. *Fix:* Append `?sslmode=require` to `DATABASE_URL` and keep `CONN_MAX_AGE = 0` during local development.
* **TypeScript errors after removing mock arrays:** Screens expecting non-null data may fail to compile. *Fix:* Add simple empty/loading guards instead of re-adding mock data.

---

## Sprint 1B — Modular RAG Pipeline, Universal LLM Plug, Rule Engine & Pure React Rework

* **Branch:** `sprint/1b-rag-pipeline-and-web-rework` (in `qualifil-backend` and `qualifil-web`)

### Design Decisions

* **Universal LLM Plug (One-Line Switch):** Because local Ollama (`qwen2.5:3b`) is temporary, `services/llm_service.py` acts as a single provider-agnostic gateway. The rest of the app calls only `generate_response(prompt, context)` and has zero knowledge of which model is running. Switching from local Ollama to Claude Haiku (or any other provider) later requires editing **one line** (`LLM_PROVIDER`) in `.env`.
* **Local-Only AI for Now:** Use `Qwen/Qwen3-Embedding-0.6B`, `Qwen/Qwen3-Reranker-0.6B`, and local Ollama (`qwen2.5:3b`) with zero paid API keys required.
* **Deterministic Eligibility:** The LLM *never* decides eligibility. All `Met` / `Unmet` / `Unknown` results come strictly from pure Python logic in `services/rule_engine.py`, and missing profile fields always return `Unknown`.
* **Modular & Minimal Files:** Only 3 service modules (`rag_service.py`, `llm_service.py`, `rule_engine.py`) inside `qualifil-backend/services/`. No unnecessary extra wrapper files.
* **Pure React Web Stack:** Strip Expo Web and React Native Web from `qualifil-web` so it runs cleanly as **React 19 + Vite + TypeScript**.

### Implementation (What to Add/Change, Why & How It Works)

#### Part 1: `qualifil-backend` (Core Intelligence Loop)

1. **Core Database Models (`apps/programs/models.py`)**
   * *What to add:* `Program` (with a `pgvector` `VectorField`), `EligibilityCriterion` (foreign key to `Program`, supporting `criterion_key`, `operator`, `expected_value`, `label`, `is_mandatory`), and `DocumentRequirement`.
   * *Why:* Separates searchable program text/vectors from structured, machine-checkable eligibility rules.
   * *How it works:* Each `Program` holds one embedding vector for semantic search; its `EligibilityCriterion` rows feed the deterministic rule engine.
2. **Program Seeding Command (`seed_programs.py`)**
   * *What to add:* A management command that reads `data/programs_seed.json` (**AICS, TUPAD, TESDA, SLP**), saves each record to Supabase, combines its text fields into one summary string, computes its embedding via `rag_service`, and stores the vector.
   * *Why:* Populates Supabase and generates embeddings in one repeatable command.
   * *How it works:* Verify the exact output dimension of `Qwen/Qwen3-Embedding-0.6B` before creating the migration so `VectorField(dimensions=...)` matches exactly.
3. **RAG Pipeline (`services/rag_service.py`)**
   * *What to add:* Three functions inside one file:
     * `embed_text(text)` — Embeds text using `Qwen/Qwen3-Embedding-0.6B`.
     * `retrieve_programs(query, top_k=4)` — Queries Supabase using `pgvector` cosine distance.
     * `rerank_programs(query, programs, top_n=3)` — Reranks matches using `Qwen/Qwen3-Reranker-0.6B`.
   * *Why:* Two-stage retrieval improves matching precision over raw keyword or single-step vector search.
   * *How it works:* Lazy-load both models once as module-level singletons so subsequent requests reuse the loaded weights in RAM.
4. **Universal LLM Plug (`services/llm_service.py`)**
   * *What to add:* A single public function `generate_discovery_response(query, ranked_programs)` plus internal provider branches selected by one environment variable (`LLM_PROVIDER="ollama"` or `"anthropic"`).
   * *Why:* Decouples the entire application from any specific LLM vendor or local runtime.
   * *How it works:* Views call only `generate_discovery_response(...)` and always receive the exact same return shape (`{ "explanation": "..." }`). When you are ready to switch from local `qwen2.5:3b` to Claude Haiku, you change **one line** in `.env` (`LLM_PROVIDER=anthropic`) without touching views, serializers, mobile, or web code.
   * *Prompt behavior:* Instruct the active model to act strictly as an **advisory guide**, citing only the reranked programs passed in context and never claiming final approval.
5. **Deterministic Rule Engine (`services/rule_engine.py`)**
   * *What to add:* Pure Python function `evaluate_eligibility(profile, program)` supporting `>=`, `<=`, `==`, `!=`, `<`, `>`, `in`, and `exists`.
   * *Why:* Ensures auditable, repeatable eligibility checks that cannot hallucinate.
   * *How it works:* For each `EligibilityCriterion`, if the profile field is missing (`None` or empty), immediately return `Unknown` (`"Missing information: <label>"`). Otherwise evaluate the operator and return `Met` or `Unmet` with a concise reason.
6. **API Endpoints (`apps/programs/views.py` & `urls.py`)**
   * *What to add:*
     * `GET /api/programs/` — Returns the 4 seeded programs.
     * `POST /api/discover/` — Runs **Embed → `pgvector` search → Rerank → `llm_service.generate_discovery_response()`**.
     * `POST /api/programs/<id>/assess/` — Evaluates a resident profile JSON payload via `rule_engine.py`.
   * *Why:* Gives both web and mobile clients a clean, minimal contract.

#### Part 2: `qualifil-web` (Pure React `package.json` Rework)

1. **Audit & Clean Dependencies (`package.json`)**
   * *What to remove:* `@expo/metro-runtime`, `@expo/vector-icons`, `expo`, `expo-status-bar`, `react-native`, `react-native-safe-area-context`, `react-native-web`, `app.json`, and Expo entry files (`index.ts`).
   * *What to keep/add:* Keep `react` (`19.x`), `react-dom` (`19.x`), `@types/react`, and `typescript`. Add `vite`, `@vitejs/plugin-react`, `@types/react-dom`, `react-router-dom`, `lucide-react`, and Tailwind CSS.
   * *Why:* Eliminates mobile bundler overhead and produces a standard, maintainable React web app.
2. **Update Build & TypeScript Config**
   * *What to add/change:* Replace `package.json` scripts with `"dev": "vite"`, `"build": "vite build"`, `"preview": "vite preview"`, and `"typecheck": "tsc --noEmit"`. Add `index.html` and `vite.config.ts`. Update `tsconfig.json` to drop `"extends": "expo/tsconfig.base"` and target standard browser DOM libraries.
   * *How it works:* Delete `node_modules/` and `package-lock.json`, then run a clean `npm install`.
3. **Replace React Native Primitives in `src/`**
   * *What to change:* Replace `<View>`, `<Text>`, `StyleSheet`, and `useWindowDimensions` with standard HTML/JSX (`<div>`, `<p>`, `<button>`) and CSS/Tailwind classes while preserving the existing prototype layout and styling.

### Acceptance Criteria

[ ] `python manage.py seed_programs` inserts **AICS, TUPAD, TESDA, and SLP** with non-null embeddings in Supabase.
[ ] `services/llm_service.py` exposes a single universal function controlled by `LLM_PROVIDER` in `.env` (views never import Ollama or Anthropic directly).
[ ] `POST /api/discover/` executes Embed → `pgvector` → Rerank → Universal LLM Plug and returns ranked programs with a grounded explanation.
[ ] `POST /api/programs/<id>/assess/` returns exact `Met` / `Unmet` / `Unknown` states (missing fields strictly return `Unknown`).
[ ] `qualifil-web/package.json` has zero Expo or React Native dependencies, and `npm run build` succeeds cleanly.

### Possible Pushbacks

* **Slow CPU inference / timeouts:** Running two 0.6B models plus `qwen2.5:3b` on CPU can take 15–40+ seconds per query. *Fix:* Use a `60s–90s` HTTP timeout inside the Ollama branch of `llm_service.py` and keep `top_k=4`, `top_n=3`.
* **Embedding dimension mismatch:** `pgvector` rejects vectors whose length does not match `VectorField(dimensions=N)`. *Fix:* Check the exact length returned by a quick test call to `embed_text("test")` before creating migrations.
* **Layout shifts after removing RN Web:** Some components may lose flex/padding defaults when `<View>` is swapped to `<div>`. *Fix:* Convert screens one at a time and check each page with `npm run typecheck`.

---

## Sprint 1C — Prototype Design Refinement & Live Demo Polish

* **Branch:** `sprint/1c-prototype-design-polish` (in `qualifil-web` and `qualifil-mobile`)

### Design Decisions

* **Build Directly on Existing Prototype Design:** Keep the existing prototype layouts, component structure, and `#2562dd` / `#d81522` / `#f8ba09` palette on `#f6f8fc` canvas. Do **not** redesign from scratch or create unnecessary new pages.
* **Honest Latency UX:** Show clear loading text while local AI runs so users know the request is working.
* **Advisory Clarity:** Display a short disclaimer on AI discovery replies and eligibility breakdowns stating results are pre-assessment guidance only.

### Implementation (What to Add/Change, Why & How It Works)

1. **Connect Existing Prototype Screens to Sprint 1B Endpoints**
   * *What to add:* One small API helper per client reading `VITE_API_BASE_URL` (web) and `EXPO_PUBLIC_API_URL` (mobile) to call `GET /api/programs/`, `POST /api/discover/`, and `POST /api/programs/<id>/assess/`.
   * *Why:* Wires real data into the existing prototype UI without scattering fetch logic across screens.
2. **Polish Loading, Error & Results States**
   * *What to change:* Add a clear progress message inside the existing discovery chat while waiting on the LLM (e.g., *"Searching programs & analyzing with AI..."*), display ranked program cards cleanly below the explanation, and add a friendly retry state if the backend is offline.
   * *Why:* Keeps the live January 4 demo smooth and resilient against local inference latency.
3. **Refine Eligibility Breakdown Display**
   * *What to change:* Inside the existing assessment view, render distinct high-contrast status chips (`#2562dd` for `MET`, `#d81522` for `UNMET`, `#f8ba09` for `UNKNOWN`) with each criterion's one-line `reason` underneath.
   * *Why:* Clearly showcases the deterministic rule engine alongside the RAG pipeline.

### Acceptance Criteria

[ ] Existing prototype design is preserved and refined using the `#2562dd` / `#d81522` / `#f8ba09` palette with zero unnecessary extra files.
[ ] Discovery chat displays a clear loading state and renders live ranked programs + explanation for **AICS, TUPAD, TESDA, and SLP**.
[ ] Eligibility breakdown clearly distinguishes `MET`, `UNMET`, and `UNKNOWN` with readable reasons.
[ ] Full live demo runs cleanly end-to-end with zero hardcoded replies.

### Possible Pushbacks

* **Mobile cannot reach laptop backend on Wi-Fi:** Phone hangs or throws a network error. *Fix:* Run Django with `python manage.py runserver 0.0.0.0:8000`, ensure both devices share the same Wi-Fi network, allow port `8000` in the firewall, and test the URL in the phone's browser first.
* **Ollama not running during demo:** `/api/discover/` returns a connection error. *Fix:* Verify `ollama serve` is active and `qwen2.5:3b` responds before presenting.