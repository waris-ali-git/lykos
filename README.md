<h1 align="center">
  <img src="docs/readme/lykos.svg" width="100%" alt="LYKOS — Static application security analysis for Express.js">
</h1>

<p align="center">
  <a href="#workflow"><strong>Workflow</strong></a> &nbsp; · &nbsp;
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#desktop"><strong>Desktop</strong></a> &nbsp; · &nbsp;
  <a href="#coverage"><strong>Coverage</strong></a> &nbsp; · &nbsp;
  <a href="#development"><strong>Development</strong></a>
</p>

**Which Express routes require a login, and where is that enforced?** LYKOS reads JavaScript source, maps route registrations to middleware and points you to the lines that need review. Its local rules engine runs without executing the application or sending source code to a model.

LYKOS is a final-year project with a **Python CLI** for offline analysis and a **Flutter desktop workspace** for reviewing findings and proposed changes on Windows.

## Workflow

<img src="docs/readme/workflow.svg" width="100%" alt="Import source files, analyze routes, review proposed changes and verify the result">

| Step | What you can do |
| --- | --- |
| **Import** | Open a local folder. The desktop workspace also accepts ZIP archives and public repository URLs. |
| **Analyze** | See which middleware appears on each supported route. Follow a finding to its file and line. |
| **Review** | Read the evidence and inspect the proposed diff before approving a supported fix. |
| **Verify** | Check the new scan after an edit. Use **Undo last fix** to restore the backup if needed. |

### A route in context

The bundled `express_good` example declares a login requirement directly beside the route.

```js
app.get('/profile', verifyToken, profile); // @lykos-require-auth verifyToken
```

The comment tells LYKOS to look for `verifyToken`. The argument before `profile` is what registers it with Express.

| Route | Result | Evidence |
| --- | --- | --- |
| `GET /profile` | `logged_in` | In `app.js` on line 8, `verifyToken` appears before the handler and matches the declaration. |
| `GET /` | `unknown` | Line 7 registers `home` directly. The file also uses `app.use()`, so the check leaves inherited protection unresolved. |

Both routes come from the same file. **An unknown route still needs review**, even when the report lists zero findings.

## Quickstart

Use PowerShell from the repository root with Python 3.10–3.12 installed. The example uses Python 3.10 and the bundled fixture. It requires no API key, model weights or running Express server.

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
Set-Location backend
python -m pip install -r requirements-lykos.txt
python -m lykos doctor --json
```

Look for `"tree_sitter": true`. The rules engine works with `"inference_ready": false`. Keep the environment active and run the example from `backend`.

```powershell
python -m lykos scan tests/lykos/fixtures/express_good --judge rules --out "$env:TEMP\lykos-example.json"
$report = Get-Content "$env:TEMP\lykos-example.json" -Raw -Encoding UTF8 | ConvertFrom-Json
$report.routes | Format-Table method, path, protection, file, line
$report.coverage
```

The CLI streams progress as JSON Lines. The saved report contains **2 supported files, 2 direct routes, 1 unknown route and 0 findings** for this example. When changing the input folder, keep the output JSON outside it.

## Desktop

The Windows workspace needs Flutter 3.38+ with Dart `>=3.10.7 <4.0.0` and the Visual Studio **Desktop development with C++** workload. Continue in the same PowerShell session from `backend`.

```powershell
python -m pip install -r requirements.txt
Set-Location ..
flutter pub get
flutter run -d windows
```

The [desktop launcher](lib/core/process/backend_service.dart) checks `http://127.0.0.1:8000/health` and starts the [FastAPI backend](backend/main.py) if needed. Open **Projects → Select folder** to load a local workspace.

The desktop app has separate integrations for repository imports, model assistance and runtime testing. The offline guarantee above applies to the CLI rules engine. Only review code and systems you own or have permission to assess.

## Coverage

| Local rules engine | Scope |
| --- | --- |
| **Source files** | UTF-8 `.js`, `.cjs` and `.mjs` files up to 1 MiB each. The inventory records skipped files and reasons. |
| **Route checks** | Direct `app.get`, `post`, `put`, `patch` and `delete` registrations with literal paths. Checks include explicit middleware requirements and selected differences between methods on the same path. |
| **Manual review** | Mounted routers, inherited middleware, handler internals, TypeScript and data flow across functions remain outside this check. |
| **Model support** | Use `--judge rules` explicitly. The CLI model judge is still in development. Optional local Qwen explanations in the desktop app are a separate feature. |

A `logged_in` result describes the middleware LYKOS recognized. The check cannot establish whether that middleware validates a token correctly or enforces resource ownership.

## Development

<details>
<summary><strong>Run the test suites</strong></summary>

From the repository root with the virtual environment active and dependencies installed, run the Python contract and fix tests followed by the Flutter tests.

```powershell
Push-Location backend
python -m pytest tests/lykos -q
Pop-Location
flutter test
```

</details>

<details>
<summary><strong>Explore the source and research</strong></summary>

| Area | Entry point |
| --- | --- |
| Desktop navigation and state | [Flutter app](lib/app.dart) · [Workspace](lib/shared/widgets/desktop_scaffold.dart) |
| Project review | [Projects](lib/features/projects/presentation/projects_screen.dart) · [Editor](lib/features/editor/presentation/editor_screen.dart) |
| Local analysis | `backend/lykos/pipeline.py` · `backend/lykos/auth_contract.py` |
| Report format | `backend/lykos/contract/scan_result.schema.json` |
| Evaluation | `training/dataset_card.md` · `training/results/summary.md` |
| Milestone notes | [Progress](PROGRESS.md) · `phases/RTM_45.md` · `phases/design/ASSETS.md` |

</details>

<p align="center"><a href="#workflow">Back to workflow ↑</a></p>
