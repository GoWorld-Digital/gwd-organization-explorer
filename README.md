# GWD — AI-Native Organization Explorer

> **GWD GENESIS ALIGNMENT — 20 NOV 2026**  
> This is an independent visual experience and simulator, not the GWD Ops Core, not a live agent control plane and not a source of institutional authority. Some existing scenes, simulations and roadmap descriptions reflect an earlier fixed organizational model. The current GWD Genesis identity is organized around **Governance, Ventures and Cortex**. Preserve useful visual assets and simulations, but mark historical/fixed structures as illustrative or legacy until updated. Clearly distinguish **APPROVED / OBSERVED / PROPOSED / SIMULATED** content; do not imply that simulated agents, departments, financial results or Ventures are operational or approved.

---


> **Explore the architecture of an AI-Native organization.**
>
> A cinematic, interactive and evidence-aware experience for exploring GWD's proposed organizational model, its capability ecosystem and illustrative business scenarios.

## Product status

**Stage:** Cinematic Genesis integration proposal, with five existing model/simulation experiences preserved.
**Public destination (proposed):** `https://explore.goworld.digital`  
**Repository:** `GoWorld-Digital/gwd-organization-explorer`  
**Organization:** GoWorld Digital (GWD)

This repository is the independent public-experience project. It is not the GWD Ops Core, not an ERP, not a live agent control plane and not an AtlasHub product.

## Run the Explorer locally

Use Node.js 22.13+ or Node.js 24 and npm. From the repository root:

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000) for the nine-scene Genesis experience: arrival, Diana's introduction, Universe Explorer, Knowledge Galaxy and five organizational environments. Select the illustrated controls to navigate, inspect units, search the model or follow the guided journey. Full desktop artwork is preserved using verified lossless images; mobile uses readable HTML controls.

Open [localhost:3000/architecture](http://localhost:3000/architecture) for the existing real 3D/2D model, catalogue, missions, business simulator and Ventures/Labs. Drag to orbit and scroll or pinch to zoom. When the canvas has keyboard focus, arrows orbit and plus/minus zoom. Escape returns to the overview. The 2D outline shares the selection with the spatial view.

The cinematic rooms are illustrated interactive environments, not yet freely traversable 3D architecture. See [the fidelity contract, implementation and limitations](docs/CINEMATIC_EXPERIENCE.md). Run `npm run test:cinematic` alongside `npm run test:browser` for the new experience checks.

The **Source catalogue** tab lists the recorded Agency Agents division counts. The initial slice represents proposed structures and candidate economic roles. The snapshot supplies no verified operational-agent inventory or financial results.

[Implementation, verification and limitations](docs/FIRST_BUILD.md) · [Desktop capture](docs/screenshots/desktop.png) · [Source catalogue](docs/screenshots/catalog.png) · [Mission simulator](docs/screenshots/missions.png) · [Business simulator](docs/screenshots/finance.png) · [Ventures & Labs](docs/screenshots/ventures.png) · [Mobile capture](docs/screenshots/mobile.png)

## Immersion and languages

The V2 branch adds optional 3D architectural studies to all five environments, editorial reading dossiers, PT / FR / EN navigation and analysis, and touch navigation for phones and landscape tablets. Use the language selector or `?lang=pt`, `?lang=fr`, `?lang=en`. Commercial names and approved image artwork retain their source form. See [implementation and verification](docs/IMMERSION_V2.md).

## Product roadmap

The Explorer will combine five connected experiences:

1. **Organization Explorer** — governance, executive leadership, shared services, business units, cost/profit centres, ventures and labs.
2. **Agency Agents Explorer** — a searchable, attributable view of the 18 divisions and 283 agent profiles inventoried from the Agency Agents source repository.
3. **Business Architecture Simulator** — illustrative cost, profit and investment-centre models.
4. **Mission Simulator** — explain how a hypothetical business mission mobilizes capabilities, units and human approvals.
5. **Ventures & Innovation** — a portfolio view of proposed labs, experiments and future ventures.

The visual grammar is cinematic and spatial, but the product remains serious, comprehensible, accessible and honest about what is proposed, catalogued, tested or operational.

## Non-negotiable truth rules

- The 283 Agency Agents profiles are a **source catalogue**, not 283 agents deployed by GWD.
- The 18 divisions are capability domains, not necessarily GWD departments.
- Governance bodies and business units shown in the first release are a **proposed organizational model** unless independently confirmed as formally constituted.
- Financial values in demos are illustrative assumptions, never actual GWD results or forecasts.
- No Agency Agents content is copied wholesale until source commit, attribution, license and file-level suitability are reviewed.
- `atlas-agent-packs` is an AtlasHub.SI project and is **out of scope** for this GWD build.
- The Explorer initially uses curated, versioned static data. It must not depend on GWD Ops Core or a database to launch.

## Read first

1. [Product brief](docs/PRODUCT_BRIEF.md)
2. [Organizational model](docs/ORGANIZATION_MODEL.md)
3. [Experience and information architecture](docs/EXPERIENCE_ARCHITECTURE.md)
4. [Art direction](docs/ART_DIRECTION.md)
5. [3D scene and interaction specification](docs/3D_SCENE_SPEC.md)
6. [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md)
7. [Agency Agents source and provenance](docs/AGENCY_AGENTS_SOURCE.md)
8. [Roadmap and acceptance criteria](docs/ROADMAP_AND_ACCEPTANCE.md)
9. [Master build prompt](prompts/MASTER_BUILD_PROMPT.md)

## Recommended implementation stack

- Next.js 16.x (Active LTS), React 19.x and TypeScript.
- Three.js + React Three Fiber 9 + Drei for the cinematic 3D scene.
- React Flow / XYFlow for precise 2D hierarchy and network views.
- GSAP for choreographed cinematic sequences and scroll-linked storytelling.
- Motion for UI transitions, shared layouts and micro-interactions.
- Tailwind CSS with a documented GWD design-token layer.
- Zod for structured data validation.
- Vitest and Playwright for tests and browser verification.

Use stable releases. Do not adopt React Three Fiber v10 alpha or a WebGPU-only architecture for the first public version. WebGL2 is the baseline; WebGPU may be evaluated behind a tested progressive-enhancement path.

## Working principles

- The public experience is read-only and privacy-safe.
- The first release has no login, no user data collection and no write path to operational systems.
- All important content has provenance and a status label.
- 3D is for spatial orientation and emotional impact; 2D is for precise reading and navigation.
- Motion must support comprehension, not compete with it.
- The app must remain useful when 3D, WebGL or motion is unavailable.

## Repository structure (target)

```
app/                         Next.js application
components/                  UI and scene components
content/                     curated organization and capability data
design/mockups/              visual direction and wireframes
docs/                        product, architecture and QA specifications
public/                      approved assets only
prompts/                     execution prompts by agent and phase
.agents/skills/              portable Agent Skills
.agents/rules/               Antigravity workspace rules
.claude/skills/              Claude Code skill mirrors
```



## Additional implementation resources
- [Financial simulation model](docs/FINANCIAL_SIMULATION_MODEL.md)
- [Accessibility and performance gates](docs/QUALITY_ACCESSIBILITY_PERFORMANCE.md)
- [Visual mockups](docs/MOCKUPS.md)
- [AI agent workflow and skills](docs/AI_AGENT_WORKFLOW.md)
- [Agent skill setup](docs/AGENT_SKILLS.md)
- [Work coordination prompt](prompts/WORK_COORDINATION_PROMPT.md)
- [Codex implementation prompt](prompts/CODEX_IMPLEMENTATION_PROMPT.md)
- [Antigravity visual prompt](prompts/ANTIGRAVITY_VISUAL_PROMPT.md)

## First engineering objective

Build a **high-fidelity vertical slice**, not a broad but shallow app:

1. Responsive cinematic opening.
2. A navigable 3D organization structure with five layers.
3. Selecting a layer opens an informative panel and a synchronized 2D view.
4. The public 18-division Agency Agents capability map is explorable with correct counts and provenance.
5. Reduced-motion and non-WebGL fallback.
6. Automated tests plus desktop, tablet and mobile screenshots.

Do not deploy or connect a production domain before the visual, content, accessibility and security gates in the roadmap are satisfied.
