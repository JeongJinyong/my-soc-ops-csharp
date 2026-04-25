## 🔧 Development Checklist
**Before committing:** Run in order (agents do this automatically)
```bash
dotnet build SocOps/SocOps.csproj       # Build
dotnet test                             # Test (when added)
```

---

# Copilot Workspace Instructions

## Project Overview
**Soc Ops** — Social Bingo game (Blazor WebAssembly, .NET 10). Players find people matching questions, mark 5×5 grid squares, first to 5-in-a-row wins.

---

## Architecture

**Components** (`SocOps/Components/`)
- `BingoBoard.razor` — Main game grid | `BingoSquare.razor` — Individual square
- `GameScreen.razor` — Match screen | `StartScreen.razor` — Launcher

**Services** (`SocOps/Services/`)
- `BingoGameService` — State mgmt, localStorage persistence
- `BingoLogicService` — Board generation, win detection

**Models** | **Data** | **Pages**
- `BingoSquareData`, `GameState`, `BingoLine` | `Questions.cs` | `Home.razor`

---

## Development

**Commands:**
```bash
dotnet build SocOps/SocOps.csproj                    # Build
dotnet run --project SocOps/SocOps.csproj            # Dev server (port 5166, hot reload)
```

**Conventions:**
- **Namespaces**: `SocOps.{Models,Services,Components,Pages}`
- **Naming**: PascalCase public, `_camelCase` private
- **Nullable**: Enabled globally (`#nullable enable`)
- **Razor**: Use `@inject`, `[Parameter]`, event handlers (`@onclick`)

---

## Styling

Custom CSS utilities in `wwwroot/css/app.css` (see `.github/instructions/css-utilities.instructions.md`):
- Layout: `.flex`, `.grid`, `.grid-cols-5`, `.items-center`
- Spacing: `.p-*`, `.px-*`, `.mb-*`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.bg-gray-*`
- Typography: `.text-xs`…`.text-5xl`, `.font-semibold`

---

## State Management

**`BingoGameService`** (Scoped):
- Holds `CurrentGameState` (Start|Playing|Won), `Board`, `WinningLine`
- Persists to localStorage via JSInterop
- Emits `OnStateChanged` event on updates
- Inject: `@inject BingoGameService GameService`

---

## Frontend & Design

For UI work: Use **frontend-design** instruction (`.github/instructions/frontend-design.instructions.md`)
- Distinctive typography & color palettes
- Motion & transitions for delight
- Avoid generic AI aesthetics

---

## Custom Agents

Available in `.github/agents/`:
- `tdd.agent.md` — Red → Green → Refactor
- `pixel-jam.agent.md` — Fast iterative design
- `quiz-master.agent.md` — Custom quizzes
- `ui-review.agent.md` — UX audit

Use: `/tdd`, `/pixel-jam`, etc. in Chat

---

## Prompts

`.github/prompts/`:
- `/setup` — Bootstrap dev environment
- `/cloud-explore` — Cloud features brainstorm

---

## Documentation

- `README.md` — Quick start
- `workshop/` — 5-part interactive lab (also online)
- `CONTRIBUTING.md` — CLA & CoC
- `.solutions/` — Reference implementations

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Hot reload fails | Restart server (`dotnet run`) |
| Build error | Check `dotnet --version` ≥ 10.0 |
| State not saving | Verify localStorage in DevTools |
| Styles broken | Check `app.css` utilities applied correctly |

---

## Git

- Auto-deploy: GitHub Pages on push to `main`
- Commit style: Conventional commits (`feat:`, `fix:`, `docs:`)
- Feature branches welcome
