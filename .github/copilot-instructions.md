# Copilot Workspace Instructions

## Project Overview

**Soc Ops** is a Social Bingo game built with **Blazor WebAssembly** (.NET 10). Players find people who match questions on a 5×5 grid and mark squares to win by getting 5 in a row—horizontally, vertically, or diagonally.

This workspace is primarily a **learning lab** for GitHub Copilot agents, with multiple reference solutions in `.solutions/` and an interactive workshop guide in `workshop/`.

---

## Architecture & Organization

### Core Application (`SocOps/`)

```
Components/       # Reusable Razor components
├── BingoBoard.razor         # Main game grid
├── BingoSquare.razor        # Individual square
├── BingoModal.razor         # Victory modal  
├── GameScreen.razor         # Match-making screen
└── StartScreen.razor        # Game launcher

Services/         # Business logic & state
├── BingoGameService.cs      # Game state, persistence (localStorage)
└── BingoLogicService.cs     # Board generation, win detection

Models/           # Data classes
├── BingoSquareData.cs       # Single square with Id, Text, IsMarked, IsFreeSpace
├── GameState.cs             # Start, Playing, Won
└── BingoLine.cs             # Represents winning line

Data/
└── Questions.cs             # Static question bank

Pages/            # Routable pages
└── Home.razor               # Main entry point

wwwroot/
├── css/app.css              # Custom CSS utility classes
└── index.html               # Entry document
```

### Learning Resources

- `workshop/` — Interactive lab guide (also online at [dotnet-presentations.github.io](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/))
  - Part 01: Setup & Context Engineering (this step ✓)
  - Part 02: Design-First Frontend
  - Part 03: Custom Quiz Master
  - Part 04: Multi-Agent Development

- `.solutions/` — Reference implementations for each workshop stage (do not modify primary workspace)

---

## Development Workflow

### Essential Commands

```bash
# Build
dotnet build SocOps/SocOps.csproj

# Run dev server (port 5166, hot reload enabled)
dotnet run --project SocOps/SocOps.csproj

# Run from SocOps directory
cd SocOps && dotnet run

# Release build
dotnet build -c Release SocOps/SocOps.csproj
```

**Development checklist:**
- [ ] `dotnet build` passes with no errors
- [ ] Code compiles without warnings
- [ ] Hot reload works (browser auto-updates on file save)

### Hot Reload & Local Development

Blazor WebAssembly supports **hot reload** during development:
- File changes to `.razor`, `.cs`, or `.css` automatically rebuild and reload in the browser
- Application state is **preserved** during reload (persisted to localStorage via `BingoGameService`)
- No manual browser refresh needed

This workspace uses `.devcontainer/` for consistent environment setup (includes .NET 10 SDK).

---

## Code Style & Conventions

### C# Conventions

- **Namespaces**: `SocOps`, `SocOps.Models`, `SocOps.Services`, `SocOps.Components`, `SocOps.Pages`
- **Naming**: PascalCase for public members, `_camelCase` for private fields
- **File organization**: One public class per file; use `namespace ClassName;` file-scoped syntax
- **Nullable**: Enabled globally—use `#nullable enable` for strict null-checking

### Razor Components (`.razor`)

- **Event handlers**: Use `@onclick`, `@onchange` with parameter names matching conventions
- **Parameters**: Declare with `[Parameter]` attribute; use property initialization for default values
- **State**: Manage in parent (`Home.razor` → `GameScreen.razor`, `StartScreen.razor`)
- **Cascading parameters**: Use for shared state (e.g., `CurrentGameState`)

### Styling: CSS Utilities

See `.github/instructions/css-utilities.instructions.md` for complete reference.

**Key utility classes:**
- Layout: `.flex`, `.flex-col`, `.grid`, `.grid-cols-5`, `.items-center`, `.justify-center`
- Spacing: `.p-*`, `.px-*`, `.py-*`, `.mb-*`, `.mx-auto`, `.gap-*`
- Colors: `.bg-accent` (primary), `.bg-marked` (selected), `.bg-gray-*`, `.text-gray-*`
- Typography: `.text-xs` to `.text-5xl`, `.font-semibold`, `.font-bold`
- Bounds: `.rounded`, `.rounded-lg`, `.shadow-sm`, `.border`

Add new utilities to `wwwroot/css/app.css` following existing patterns.

---

## State Management

**`BingoGameService`** (Scoped service):
- Manages `CurrentGameState` (Start, Playing, Won)
- Holds `Board` (List<BingoSquareData>), `WinningLine` (nullable)
- Persists game state to browser localStorage via JSInterop
- Emits `OnStateChanged` event when state updates
- Injected into components via `@inject BingoGameService GameService`

**Pattern:**
1. Component calls service method
2. Service updates internal state
3. Service calls `NotifyStateChanged()` 
4. Event triggers component re-render

---

## Frontend & Design

For design tasks (new pages, themes, component redesigns), use the **frontend-design** instruction:
```
/frontend-design
```

This instruction emphasizes:
- **Creative, distinctive aesthetics** (avoid generic AI designs)
- **Typography**: Distinctive font choices
- **Color & theme**: Cohesive, bold palettes with CSS variables  
- **Motion**: High-impact page transitions and micro-interactions
- **Depth & atmosphere**: Gradients, patterns, contextual effects

See `.github/instructions/frontend-design.instructions.md` for details.

---

## Custom Agents

Several specialized agents are available in `.github/agents/`:

| Agent | Purpose |
|-------|---------|
| `tdd.agent.md` | Test-driven development workflow (Red → Green → Refactor) |
| `pixel-jam.agent.md` | Fast iterative design & theming |
| `quiz-master.agent.md` | Generate custom quiz themes & content |
| `ui-review.agent.md` | UX review & accessibility audit |
| `cloud-explore.agent.md` | Brainstorm cloud features & APIs |

Use via slash commands in Copilot Chat: `/tdd`, `/pixel-jam`, etc.

---

## Prompts & Expected Outputs

Available prompts (`.github/prompts/`):

- **`/setup`** — Bootstrap development environment (verify SDK, build, run server, open browser)
- **`/cloud-explore`** — Brainstorm cloud features (AI, auth, analytics, etc.)

---

## Git & Publishing

- **Auto-deploy**: GitHub Pages CI/CD triggered on push to `main` (GitHub Actions)
- **Branch strategy**: Use feature branches; PRs welcome
- **Commit message style**: Conventional commits recommended (`feat:`, `fix:`, `docs:`, `chore:`)
- **CLA requirement**: See `CONTRIBUTING.md`

---

## Debugging & Troubleshooting

### Common Issues

| Problem | Solution |
|---------|----------|
| Hot reload not working | Restart dev server (`dotnet run`), clear browser cache |
| Build fails on .NET version | Verify `dotnet --version` → must be 10.0+ |
| Styles not applying | Check `.grid-cols-5` vs other custom utilities in `app.css` |
| State not persisting | `BingoGameService` uses localStorage; check browser storage permissions |

### Browser DevTools

- **F12**: Open Chrome DevTools
- **Console**: Check for JS errors
- **Network**: Verify Blazor WebAssembly bundles load (`.wasm`, `.js`)
- **Storage**: Inspect localStorage key `bingo-game-state`

---

## Documentation & Further Reading

- **README.md** — Project overview, quick start
- **workshop/** — Interactive 4-part lab guide
- **CONTRIBUTING.md** — CLA & code of conduct
- **docs/** — Hosted lab documentation (HTML)
- `.github/instructions/` — Specialized guidance for CSS, frontend design
- `.github/agents/` — Custom agent configs for specific workflows

---

## Before Committing

- [ ] `dotnet build SocOps/SocOps.csproj` passes
- [ ] No unused variables or imports
- [ ] CSS changes follow utility class patterns in `app.css`
- [ ] New components have clear `@parameters` and descriptive naming
- [ ] Git commit message follows conventions
