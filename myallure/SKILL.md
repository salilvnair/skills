---
name: myallure
description: "Scaffolds a production-grade Python pytest + Allure reporting project. Flat test structure by default, zero-touch auto-enriched Allure reports, cross-platform run scripts. Trigger when user says: create myallure project, scaffold allure project, or /myallure."
trigger: /myallure
---

# /myallure

Scaffold a complete Python project with **pytest + allure-pytest**, zero-touch auto-enriched Allure reports, and cross-platform run scripts.

Default structure is flat (`tests/test.md` + `tests/test_<name>.py`). If the user describes a structure (sprints, feature areas, modules), create subfolders accordingly — but never impose one unless asked.

When invoked, you will:
1. Ask for the **project name** (used as folder name and `pyproject.toml` name).
2. Ask for a **one-line description** of the project.
3. Ask if they want a specific **folder structure inside `tests/`** — if they say nothing, use flat.
4. Create every file listed in this skill — no shortcuts, no stubs.

---

## Project Structure to Scaffold

**Default (flat):**

```
<project-name>/
├── pyproject.toml                   ← build + pytest + dev deps
├── run_tests.sh                     ← macOS / Linux test runner
├── run_tests.ps1                    ← Windows PowerShell test runner
├── .gitignore
├── src/
│   └── <package>/
│       └── __init__.py              ← main package (empty to start)
└── tests/
    ├── __init__.py
    ├── conftest.py                  ← ROOT conftest — autouse Allure enrichment
    ├── test.md                      ← human-readable spec (what is tested + how to run)
    └── test_<name>.py               ← test file (name matches what is being tested)
```

**With subfolders (only when user asks):**

```
tests/
├── __init__.py
├── conftest.py
├── <area-1>/
│   ├── test.md
│   └── test_<name>.py
└── <area-2>/
    ├── test.md
    └── test_<name>.py
```

Subfolder names are whatever the user calls their feature areas — `sprint-1`, `auth`, `api`, `core`, `MEM-1`, `UA-2`, anything. The conftest handles all of them automatically.

---

## Step-by-Step Scaffold Instructions

### Step 1 — `pyproject.toml`

Replace `<PROJECT_NAME>` with the project name and `<DESCRIPTION>` with the one-liner.

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "<PROJECT_NAME>"
version = "0.1.0"
description = "<DESCRIPTION>"
requires-python = ">=3.11"
license = { text = "MIT" }
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-asyncio>=0.23",
    "allure-pytest>=2.13",
    "allure-python-commons>=2.13",
    "pytest-rerunfailures>=14.0",
    "ruff>=0.4",
]

[tool.hatch.build.targets.wheel]
packages = ["src/<PROJECT_NAME>"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py311"
```

> **Note:** Replace `<PROJECT_NAME>` in `packages` with the Python-import-safe package name (lowercase, underscores). For example project name `my-engine` → package `my_engine`.

---

### Step 2 — `tests/conftest.py`

This is the **core of the whole system**. Copy this file verbatim — do not simplify it.  
It is a single `autouse=True` fixture that fires for every test and enriches Allure with:

- Epic / Feature / Story hierarchy (derived from sprint folder + module name)
- Semantic tags (Positive Test, Negative Test, Edge Case, Security, Bulk/Batch, …)
- Auto-assigned severity (BLOCKER → CRITICAL → NORMAL → MINOR → TRIVIAL)
- HTML description (component, sprint, fixture list, expected-behaviour sentence)
- Step 🏗️ **Test Context** — `context.json` with node_id, file, line, class, sprint, fixtures
- Step 📦 **Modules Under Test** — every `src.*` import found in the test module
- Step 📜 **Behaviour Contract** — `contract.json` with expected outcome, severity, tags
- Step 🔎 **Assertion Inventory** — numbered list of every `assert` statement
- Step ⏱️ **Execution Summary** — duration ms, assertion count after the test runs
- Step 📥 **Fixture Snapshot** — every injected fixture value serialised to JSON
- Step 📝 **Test Implementation** — full source of the test function
- Parameter chips — Sprint, Class, Assertions, Severity, Module + each fixture value

```python
"""
tests/conftest.py — Root conftest.

Single autouse fixture that enriches every test in the Allure report with:

  ► Epic / Feature / Story  hierarchy (sprint → module → class)
  ► Semantic tags            Positive Test | Negative Test | Edge Case |
                             Security | Bulk/Batch | Registry/Factory | …
  ► HTML Description         Component under test, sprint, fixture list,
                             expected behaviour, where to look in the report
  ► 🏗️ Test Context          Pre-run JSON: node_id, file, line, class, sprint
  ► 📦 Modules Under Test    Every src.* import in the test module
  ► 📜 Behaviour Contract    Pre-run JSON: expected, severity, tags, assertions count
  ► 🔎 Assertion Inventory   Numbered list of every assert statement
  ► ⏱️ Execution Summary     Post-run JSON: duration, assertion count, fixture count
  ► 📥 Fixture Snapshot      Post-run JSON: every injected value serialised
  ► 📝 Test Implementation   Full source of the test function (assertions visible)
  ► Parameter chips          allure.dynamic.parameter() for each fixture

Zero changes to individual test files required.
"""

from __future__ import annotations

import inspect
import json
import re
import textwrap
import time
from pathlib import Path
from typing import Any

import allure
from allure_commons.model2 import StatusDetails
from allure_commons.types import Severity
import pytest


# ── Store per-phase outcome on the item so fixtures can read it ───────────────
@pytest.hookimpl(tryfirst=True, hookwrapper=True)
def pytest_runtest_makereport(item, call):
    """Attach the phase report to item.rep_<when> for fixture teardown use."""
    outcome = yield
    setattr(item, f"rep_{call.when}", outcome.get_result())


# ── Feature / sprint name maps ────────────────────────────────────────────────
# EXTEND THESE as you add sprints. Key = module filename without "test_" prefix.
# Sprint keys are the numeric string found after "sprint-" in the folder path.

_FEATURE_NAMES: dict[str, str] = {
    # Add entries like: "test_my_module": "My Module (Short Description)"
    # Example:
    # "test_core":         "Core Abstractions (base classes + factories)",
    # "test_api":          "REST API (routes + request/response models)",
    # "test_ingestion":    "Data Ingestion (parsers + pipeline)",
}

_SPRINT_DESCRIPTIONS: dict[str, str] = {
    # Add entries like: "1": "Sprint 1 — Core Abstractions"
    # Example:
    # "1":  "Sprint 1 — Core Abstractions",
    # "2":  "Sprint 2 — Data Layer",
    # "3":  "Sprint 3 — REST API",
}


# ── Semantic tag inference ────────────────────────────────────────────────────

_TAG_RULES: list[tuple[re.Pattern[str], str]] = [
    (re.compile(r"error|fail|invalid|reject|wrong|bad|unauthori|forbidden|raises|blocked|deny", re.I), "Negative Test"),
    (re.compile(r"empty|_none|none_|null|missing|unknown|not_found|circular|no_result",          re.I), "Edge Case"),
    (re.compile(r"idempotent|deterministic|consistent|stable",                                   re.I), "Idempotency"),
    (re.compile(r"bulk|batch|list|multiple|many|all_|_all$|group",                               re.I), "Bulk / Batch"),
    (re.compile(r"contract|schema|interface|type_check|validate_type",                           re.I), "Contract Test"),
    (re.compile(r"parse|extract|detect|convert|format|transform",                                re.I), "Parsing / Extraction"),
    (re.compile(r"register|factory|lookup|resolve|dispatch|instantiat",                          re.I), "Registry / Factory"),
    (re.compile(r"security|auth|rate.?limit|scrub|sanitize|inject|xss|sql.?inject",              re.I), "Security"),
    (re.compile(r"async|concurrent|parallel|timeout|await",                                      re.I), "Async / Concurrency"),
    (re.compile(r"construct|create|init|basic|simple|smoke",                                     re.I), "Smoke Test"),
]


def _infer_tags(test_name: str, class_name: str | None) -> list[str]:
    full = f"{class_name or ''} {test_name}"
    tags: list[str] = []
    is_negative = False
    for pattern, tag in _TAG_RULES:
        if pattern.search(full):
            tags.append(tag)
            if tag in ("Negative Test", "Edge Case"):
                is_negative = True
    if not is_negative:
        tags.append("Positive Test")
    return tags


# ── Expected-behaviour sentence builder ──────────────────────────────────────

def _extract_expected_behavior(test_name: str) -> str:
    name = test_name.replace("test_", "")
    words = name.split("_")
    verb_map = {
        "returns":      "return",   "raises":   "raise",    "has":    "have",
        "is":           "be",       "emits":    "emit",     "includes":"include",
        "allows":       "allow",    "blocks":   "block",    "finds":  "find",
        "creates":      "create",   "splits":   "split",    "detects":"detect",
        "validates":    "validate", "fails":    "fail",     "rejects":"reject",
        "passes":       "pass",     "deduplicates": "deduplicate",
    }
    for verb, action in verb_map.items():
        if verb in words:
            idx = words.index(verb)
            subject = " ".join(words[:idx]) or "it"
            what    = " ".join(words[idx + 1:]) or "correctly"
            negative = " <em>(negative / error path)</em>" if action in ("fail", "reject", "raise") else ""
            return f"<code>{subject}</code> should <strong>{action} {what}</strong>{negative}."
    return f"After running <code>{name.replace('_', ' ')}</code> — all assertions should pass."


# ── HTML description builder ──────────────────────────────────────────────────

def _build_description_html(
    test_name: str,
    class_name: str | None,
    func: Any,
    sprint_num: str | None,
) -> str:
    human          = test_name.replace("test_", "").replace("_", " ").title()
    doc            = inspect.getdoc(func) or ""
    fixture_params = [p for p in inspect.signature(func).parameters if p not in ("self", "request")]

    lines: list[str] = [f"<h3>🔬 {human}</h3>"]
    if doc:
        lines.append(f"<p>{doc}</p>")

    meta: list[str] = []
    if class_name:
        meta.append(f"📦 <b>Component:</b> <code>{class_name.replace('Test','').strip() or class_name}</code>")
    if sprint_num:
        meta.append(f"🏃 <b>Sprint:</b> {_SPRINT_DESCRIPTIONS.get(sprint_num, f'Sprint {sprint_num}')}")
    if meta:
        lines.append("<p>" + " &nbsp;|&nbsp; ".join(meta) + "</p>")

    lines.append("<h3>📥 Inputs</h3>")
    if fixture_params:
        lines.append("<ul>")
        for p in fixture_params:
            lines.append(f"  <li><code>{p}</code> — injected fixture "
                         f"(see <em>Fixture Snapshot</em> step for actual value)</li>")
        lines.append("</ul>")
    else:
        lines.append("<p>No fixtures — test constructs its own data inline.</p>")

    lines += [
        "<h3>✅ Expected Behaviour</h3>",
        f"<p>{_extract_expected_behavior(test_name)}</p>",
        "<h3>🔍 Evidence in this report</h3>",
        "<ul>",
        "  <li><b>🏗️ Test Context</b> — pre-run JSON (node_id, file, line, sprint)</li>",
        "  <li><b>📜 Behaviour Contract</b> — expected outcome, severity, tags</li>",
        "  <li><b>🔎 Assertion Inventory</b> — every assert statement listed</li>",
    ]
    if fixture_params:
        lines.append("  <li><b>📥 Fixture Snapshot</b> — actual values of every injected fixture</li>")
    lines += [
        "  <li><b>📝 Test Implementation</b> — exact source code showing what is asserted</li>",
        "  <li><b>Parameters chips</b> (top of this panel) — each fixture value as a chip</li>",
        "</ul>",
    ]
    return "\n".join(lines)


# ── Severity auto-assignment ──────────────────────────────────────────────────
# Rules evaluated top-to-bottom; first match wins.

_SEVERITY_RULES: list[tuple[re.Pattern[str], Severity]] = [
    (re.compile(r"security|auth|rate.?limit|scrub|sanitiz|inject|xss|sql.?inject|forbidden|unauthori", re.I), Severity.BLOCKER),
    (re.compile(r"contract|schema|interface|ingester|pipeline",                                         re.I), Severity.CRITICAL),
    (re.compile(r"parse|extract|detect|search|query|agent|dedup|community",                             re.I), Severity.NORMAL),
    (re.compile(r"empty|_none|none_|missing|unknown|no_result|idempotent|smoke|basic|simple",           re.I), Severity.MINOR),
    (re.compile(r"error|fail|invalid|reject|raises|blocked|bad_|wrong_",                                re.I), Severity.TRIVIAL),
]


def _infer_severity(test_name: str, class_name: str | None, module_name: str) -> Severity:
    full = f"{module_name} {class_name or ''} {test_name}"
    for pattern, severity in _SEVERITY_RULES:
        if pattern.search(full):
            return severity
    return Severity.NORMAL


# ── Assertion inventory extractor ─────────────────────────────────────────────

_ASSERT_RE = re.compile(r"^\s*(assert\b.+)$", re.MULTILINE)


def _extract_assertions(func: Any) -> list[str]:
    """Return every assert statement from the test function source."""
    try:
        source = textwrap.dedent(inspect.getsource(func))
        return [m.group(1).strip() for m in _ASSERT_RE.finditer(source)]
    except (OSError, TypeError):
        return []


# ── Fixture value serialiser ──────────────────────────────────────────────────

_SKIP_FIXTURES: frozenset[str] = frozenset({
    "request", "tmp_path", "tmp_path_factory", "tmpdir", "tmpdir_factory",
    "capfd", "capfdbinary", "capsys", "capsysbinary", "caplog",
    "monkeypatch", "pytestconfig", "record_property", "record_xml_attribute",
    "cache", "doctest_namespace", "_allure_rich_metadata", "worker_id",
})


def _safe_serialize(val: Any, max_chars: int = 2000) -> str:
    if val is None:
        return "null"
    cls_name = type(val).__name__
    if "Mock" in cls_name or "Patch" in cls_name:
        spec = getattr(val, "_spec_class", None)
        return f"<{cls_name}{f', spec={spec.__name__}' if spec else ''}>"
    if isinstance(val, (bool, int, float)):
        return json.dumps(val)
    if isinstance(val, str):
        return json.dumps(val[:500])
    if hasattr(val, "model_dump"):
        try:
            return json.dumps(val.model_dump(), default=str, indent=2)[:max_chars]
        except Exception:
            pass
    if hasattr(val, "dict") and callable(getattr(val, "dict")):
        try:
            return json.dumps(val.dict(), default=str, indent=2)[:max_chars]
        except Exception:
            pass
    if isinstance(val, (list, tuple)):
        try:
            return json.dumps(list(val)[:30], default=str, indent=2)[:max_chars]
        except Exception:
            pass
    if isinstance(val, dict):
        try:
            return json.dumps(dict(list(val.items())[:30]), default=str, indent=2)[:max_chars]
        except Exception:
            pass
    return repr(val)[:max_chars]


# ── Source import resolver ───────────────────────────────────────────────────

def _get_src_imports(module: Any, package_prefix: str = "src") -> list[str]:
    """Return every <package>.* symbol imported by the test module."""
    try:
        source = inspect.getsource(module)
    except (OSError, TypeError):
        return []
    results: set[str] = set()
    for m in re.finditer(rf"from\s+({re.escape(package_prefix)}[\w.]+)\s+import\s+([^#\n]+)", source):
        mod = m.group(1)
        for raw in re.split(r"[,\(\)]", m.group(2)):
            name = raw.strip().split(" as ")[0].strip()
            if name and re.match(r"^[A-Za-z_]\w*$", name):
                results.add(f"{mod}.{name}")
    for m in re.finditer(rf"^import\s+({re.escape(package_prefix)}[\w.]+)", source, re.MULTILINE):
        results.add(m.group(1))
    return sorted(results)


# ── Main autouse fixture ──────────────────────────────────────────────────────

@pytest.fixture(autouse=True)
def _allure_rich_metadata(request):
    """
    Injected into every test. Enriches every Allure record with:
    ► Epic / Feature / Story hierarchy
    ► Semantic tags + auto-assigned severity
    ► HTML description
    ► SET UP   — Test Context / Modules Under Test / Behaviour Contract / Assertion Inventory
    ► TEAR DOWN — Execution Summary / Fixture Snapshot / Test Implementation
    ► Parameter chips — Sprint, Class, Assertions, Severity, Module + each fixture value
    """
    fspath      = Path(str(request.fspath))
    func        = request.node.function
    test_name   = request.node.originalname or request.node.name
    cls         = request.node.cls
    class_name  = cls.__name__ if cls else None

    # ── Hierarchy ─────────────────────────────────────────────────────────────
    sprint_match = re.search(r"sprint-(\w+)", str(fspath))
    sprint_num   = sprint_match.group(1) if sprint_match else None
    if sprint_num:
        allure.dynamic.epic(_SPRINT_DESCRIPTIONS.get(sprint_num, f"Sprint {sprint_num}"))

    module_name = request.module.__name__.split(".")[-1]
    allure.dynamic.feature(
        _FEATURE_NAMES.get(module_name, module_name.replace("test_", "").replace("_", " ").title())
    )
    allure.dynamic.story(class_name or "module-level functions")

    # ── Computed metadata ─────────────────────────────────────────────────────
    severity    = _infer_severity(test_name, class_name, module_name)
    tags        = _infer_tags(test_name, class_name)
    assertions  = _extract_assertions(func)
    src_imports = _get_src_imports(request.module)
    sig         = inspect.signature(func)
    param_names = [p for p in sig.parameters if p not in ("self", "request")]
    try:
        _, line_no = inspect.getsourcelines(func)
    except (OSError, TypeError):
        line_no = 0

    # ── Title + severity + tags + description ─────────────────────────────────
    allure.dynamic.title(test_name.replace("test_", "").replace("_", " ").title())
    allure.dynamic.severity(severity)
    for tag in tags:
        allure.dynamic.tag(tag)
    allure.dynamic.description_html(
        _build_description_html(test_name, class_name, func, sprint_num)
    )

    # ── Parameter chips ───────────────────────────────────────────────────────
    allure.dynamic.parameter("Sprint",     f"Sprint {sprint_num}" if sprint_num else "N/A")
    allure.dynamic.parameter("Class",      class_name or "module-level")
    allure.dynamic.parameter("Assertions", str(len(assertions)))
    allure.dynamic.parameter("Severity",   severity.value.title())
    allure.dynamic.parameter("Module",     module_name.replace("test_", ""))

    # ════════════════════════════════════════════════════════════════════════
    # SET UP STEPS
    # ════════════════════════════════════════════════════════════════════════

    with allure.step("🏗️ Test Context"):
        allure.attach(
            json.dumps({
                "node_id":   request.node.nodeid,
                "file":      str(fspath).split("tests/")[-1],
                "line":      line_no,
                "class":     class_name,
                "module":    module_name,
                "sprint":    sprint_num,
                "fixtures":  param_names,
            }, indent=2),
            name="context.json",
            attachment_type=allure.attachment_type.JSON,
        )

    if src_imports:
        with allure.step(f"📦 Modules Under Test ({len(src_imports)})"):
            allure.attach(
                "\n".join(src_imports),
                name="imports.txt",
                attachment_type=allure.attachment_type.TEXT,
            )

    with allure.step("📜 Behaviour Contract"):
        allure.attach(
            json.dumps({
                "component":       class_name or module_name,
                "expected":        _extract_expected_behavior(test_name),
                "fixtures":        param_names,
                "assertion_count": len(assertions),
                "severity":        severity.value,
                "tags":            tags,
            }, indent=2),
            name="contract.json",
            attachment_type=allure.attachment_type.JSON,
        )

    if assertions:
        with allure.step(f"🔎 Assertion Inventory ({len(assertions)} checks)"):
            allure.attach(
                "\n".join(f"  {i+1:>2}. {a}" for i, a in enumerate(assertions)),
                name="assertions.txt",
                attachment_type=allure.attachment_type.TEXT,
            )

    # ════════════════════════════════════════════════════════════════════════
    # TEST RUNS
    # ════════════════════════════════════════════════════════════════════════
    _start = time.monotonic()
    yield
    _duration_ms = round((time.monotonic() - _start) * 1000, 2)

    # ════════════════════════════════════════════════════════════════════════
    # TEAR DOWN STEPS
    # ════════════════════════════════════════════════════════════════════════

    with allure.step(f"⏱️ Execution Summary — {_duration_ms}ms"):
        allure.attach(
            json.dumps({
                "duration_ms":        _duration_ms,
                "assertions_checked": len(assertions),
                "fixture_count":      len(param_names),
                "modules_tested":     len(src_imports),
            }, indent=2),
            name="execution_summary.json",
            attachment_type=allure.attachment_type.JSON,
        )

    resolved: dict[str, str] = {}
    for name, val in request.node.funcargs.items():
        if name.startswith("_") or name in _SKIP_FIXTURES:
            continue
        serialized = _safe_serialize(val)
        resolved[name] = serialized
        allure.dynamic.parameter(name, repr(val)[:300])

    if resolved:
        with allure.step(f"📥 Fixture Snapshot ({len(resolved)} fixture(s))"):
            allure.attach(
                json.dumps(resolved, indent=2, default=str),
                name="fixtures.json",
                attachment_type=allure.attachment_type.JSON,
            )

    try:
        source = textwrap.dedent(inspect.getsource(func))
        with allure.step("📝 Test Implementation"):
            allure.attach(
                source,
                name="test_source.py",
                attachment_type=allure.attachment_type.TEXT,
            )
    except (OSError, TypeError):
        pass

    # Fix: Allure 2.42+ needs statusDetails.message for passed tests
    # so categories.json messageRegex matches them.
    _call_rep = getattr(request.node, "rep_call", None)
    if _call_rep is not None and _call_rep.passed:
        try:
            _listener = request.config.pluginmanager.get_plugin("allure_listener")
            if _listener is not None:
                _uuid = _listener._cache.get(request.node.nodeid)
                if _uuid:
                    _tr = _listener.allure_logger.get_test(_uuid)
                    if _tr is not None and _tr.statusDetails is None:
                        _tr.statusDetails = StatusDetails(message="passed", trace="")
        except Exception:
            pass
```

---

### Step 3 — `run_tests.sh` (macOS / Linux)

```bash
#!/usr/bin/env bash
# run_tests.sh — run pytest with Allure reporting
# Usage:
#   ./run_tests.sh                          # all tests
#   ./run_tests.sh tests/auth/              # specific folder
#   ./run_tests.sh -k "test_my_feature"     # by name filter
#   ./run_tests.sh --no-report              # skip allure open (CI mode)

set -euo pipefail
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$SCRIPT_DIR"

ALLURE_RESULTS="allure-results"
ALLURE_REPORT="allure-report"
OPEN_REPORT=true
PYTEST_ARGS=()

for arg in "$@"; do
  if [[ "$arg" == "--no-report" ]]; then
    OPEN_REPORT=false
  else
    PYTEST_ARGS+=("$arg")
  fi
done

# Activate venv if present
if [ -d ".venv" ]; then
  # shellcheck disable=SC1091
  source .venv/bin/activate
  PYTHON=".venv/bin/python"
else
  PYTHON="python3"
fi

echo "🧪  Running tests..."
rm -rf "$ALLURE_RESULTS"
"$PYTHON" -m pytest tests/ -v --alluredir="$ALLURE_RESULTS" "${PYTEST_ARGS[@]+"${PYTEST_ARGS[@]}"}"

echo ""
echo "✅  Tests finished. Results in: $ALLURE_RESULTS/"

if $OPEN_REPORT; then
  if command -v allure &>/dev/null; then
    echo "📊  Generating Allure report..."
    allure generate "$ALLURE_RESULTS" -o "$ALLURE_REPORT" --clean
    allure open "$ALLURE_REPORT"
  else
    echo "ℹ️   allure CLI not found."
    echo "    Install: brew install allure   (macOS)"
    echo "    Install: scoop install allure  (Windows via Scoop)"
    echo "    Or:      npm install -g allure-commandline"
    echo ""
    echo "    Then run: allure generate $ALLURE_RESULTS -o $ALLURE_REPORT --clean && allure open $ALLURE_REPORT"
  fi
fi
```

Make it executable after creating it:
```bash
chmod +x run_tests.sh
```

---

### Step 4 — `run_tests.ps1` (Windows PowerShell)

```powershell
# run_tests.ps1 — run pytest with Allure reporting on Windows
# Usage:
#   .\run_tests.ps1                          # all tests
#   .\run_tests.ps1 tests/auth/              # specific folder
#   .\run_tests.ps1 -k "test_my_feature"     # by name filter
#   .\run_tests.ps1 --no-report              # skip allure open (CI mode)

param(
    [switch]$NoReport,
    [Parameter(ValueFromRemainingArguments=$true)]
    [string[]]$PytestArgs
)

$ErrorActionPreference = "Stop"
$ScriptDir = Split-Path -Parent $MyInvocation.MyCommand.Path
Set-Location $ScriptDir

$AllureResults = "allure-results"
$AllureReport  = "allure-report"

# Pick Python from venv if present
if (Test-Path ".venv\Scripts\python.exe") {
    $Python = ".venv\Scripts\python.exe"
} elseif (Test-Path ".venv\Scripts\python3.exe") {
    $Python = ".venv\Scripts\python3.exe"
} else {
    $Python = "python"
}

Write-Host "🧪  Running tests..." -ForegroundColor Cyan

if (Test-Path $AllureResults) {
    Remove-Item -Recurse -Force $AllureResults
}

$pytestCmd = @("-m", "pytest", "tests/", "-v", "--alluredir=$AllureResults") + $PytestArgs
& $Python @pytestCmd

Write-Host ""
Write-Host "✅  Tests finished. Results in: $AllureResults\" -ForegroundColor Green

if (-not $NoReport) {
    if (Get-Command allure -ErrorAction SilentlyContinue) {
        Write-Host "📊  Generating Allure report..." -ForegroundColor Cyan
        allure generate $AllureResults -o $AllureReport --clean
        allure open $AllureReport
    } else {
        Write-Host "ℹ️  allure CLI not found." -ForegroundColor Yellow
        Write-Host "   Install: scoop install allure"
        Write-Host "   Or:      npm install -g allure-commandline"
        Write-Host ""
        Write-Host "   Then run: allure generate $AllureResults -o $AllureReport --clean; allure open $AllureReport"
    }
}
```

---

### Step 5 — `tests/__init__.py`

```python
```
*(empty file)*

---

### Step 6 — `tests/test.md`

Sits next to the test file(s) in `tests/` (or in a subfolder if subfolders are used).  
One `test.md` per folder. Template:

```markdown
# <Area / Feature Name>

## What is Tested

- `ClassName.method_name` — what contract is checked
- Edge case: empty input / missing key / invalid value
- Error path: what exception is raised and why

## How to Run

```bash
# macOS / Linux — all tests in this folder
./run_tests.sh tests/

# Windows
.\run_tests.ps1 tests/

# pytest directly (no Allure report generation)
.venv/bin/python -m pytest tests/ -v --tb=short

# Filter by name
.venv/bin/python -m pytest tests/ -k "test_my_thing" -v
```

## Expected Result

All tests pass. <Note any mocking — e.g. "No external DB required — all DB calls are mocked.">

## Example Scenario

```
Input:  <what you pass in>
Output: <what you expect back>
```
```

---

### Step 7 — `tests/test_<name>.py`

Name this file after what it tests — `test_user.py`, `test_payments.py`, `test_api.py`, etc.
The filename (without `test_` prefix) becomes the Allure **Feature** label automatically.

```python
"""
tests/test_<name>.py — <Short description of what this file tests>.
"""

from __future__ import annotations

import pytest
from unittest.mock import MagicMock


# ── Helpers ───────────────────────────────────────────────────────────────────

def _make_mock_db(fetchone=None, fetchall=None):
    """Standard psycopg2-style mock: supports cursor as context manager."""
    conn   = MagicMock()
    cursor = MagicMock()
    conn.cursor.return_value.__enter__ = lambda s: cursor
    conn.cursor.return_value.__exit__  = MagicMock(return_value=False)
    if fetchone is not None:
        cursor.fetchone.return_value = fetchone
    if fetchall is not None:
        cursor.fetchall.return_value = fetchall
    return conn, cursor


# ── Example: class-based tests ────────────────────────────────────────────────

class TestExampleDataclass:
    """Tests for the ExampleDataclass (replace with your real class)."""

    def test_creates_with_required_fields(self):
        # Replace with your real import and instantiation
        obj = {"id": "abc", "name": "hello"}
        assert obj["id"] == "abc"
        assert obj["name"] == "hello"

    def test_name_cannot_be_empty(self):
        with pytest.raises((ValueError, Exception)):
            # Replace with your real validation
            raise ValueError("name cannot be empty")

    def test_to_dict_has_expected_keys(self):
        obj = {"id": "abc", "name": "hello", "active": True}
        assert "id" in obj
        assert "name" in obj
        assert "active" in obj


# ── Example: module-level tests (no class) ────────────────────────────────────

def test_basic_addition():
    """Smoke test — verifies pytest is wired correctly."""
    assert 1 + 1 == 2


def test_empty_list_returns_empty(tmp_path):
    """Edge case — empty input produces empty output."""
    result = []
    assert result == []


# ── Example: async test ────────────────────────────────────────────────────────

async def test_async_operation():
    """Async test — asyncio_mode=auto so no decorator needed."""
    import asyncio
    await asyncio.sleep(0)
    assert True
```

---

### Step 8 — `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
.venv/
*.egg-info/
dist/
build/

# Allure
allure-results/
allure-report/

# IDE
.idea/
.vscode/
*.swp

# macOS
.DS_Store
```

---

## Setting Up the Virtual Environment

After scaffolding, tell the user to run these commands to install dependencies:

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

---

## Running Tests

### macOS / Linux

```bash
# All tests
./run_tests.sh

# Specific subfolder (if you created subfolders)
./run_tests.sh tests/auth/
./run_tests.sh tests/api/

# By test name filter
./run_tests.sh -k "test_creates"

# All tests, no browser (CI mode)
./run_tests.sh --no-report

# Verbose with full tracebacks
./run_tests.sh -v --tb=long
```

### Windows (PowerShell)

```powershell
# All tests
.\run_tests.ps1

# Specific subfolder
.\run_tests.ps1 tests/auth/

# By test name filter
.\run_tests.ps1 -k "test_creates"

# All tests, no browser (CI mode)
.\run_tests.ps1 -NoReport
```

### Pytest directly (no Allure report generation)

```bash
.venv/bin/python -m pytest tests/ -v --tb=short
.venv/bin/python -m pytest tests/auth/ -v
.venv/bin/python -m pytest -k "test_creates_with" -v
```

### Generate + open Allure report manually

```bash
allure generate allure-results -o allure-report --clean
allure open allure-report
```

Install Allure CLI:

```bash
brew install allure         # macOS
scoop install allure        # Windows (Scoop)
npm install -g allure-commandline   # any platform via Node
```

---

## How to Write Tests

### Rule 1 — Folder structure: flat by default, subfolders on request

**Default — everything in `tests/`:**

```
tests/
├── conftest.py
├── test.md
├── test_user.py
├── test_payments.py
└── test_api.py
```

**With subfolders — only when the user describes areas or asks for grouping:**

```
tests/
├── conftest.py
├── auth/
│   ├── test.md
│   └── test_auth.py
├── payments/
│   ├── test.md
│   └── test_payments.py
└── api/
    ├── test.md
    └── test_api.py
```

Subfolder names can be anything: `auth`, `sprint-1`, `MEM-1`, `api-v2`, `core`. The conftest picks up any subfolder pattern — if the path contains `sprint-(\w+)` it uses that as the Allure Epic; otherwise the Epic falls back to the module name.

### Rule 2 — File naming

```
tests/test_<what_is_tested>.py
tests/<area>/test_<what_is_tested>.py   ← with subfolders
```

The filename without the `test_` prefix becomes the Allure **Feature** label automatically. For a nicer label add an entry to `_FEATURE_NAMES` in `conftest.py` — but it works without it too.

### Rule 3 — Class naming

```python
class TestMyComponent:      # → Story: "MyComponent"
    def test_does_x(self):  # → Allure Title: "Does X"
        ...
```

All tests in a class share the same Allure **Story**. Module-level functions (no class) get Story = `"module-level functions"`.

### Rule 4 — Test naming drives Allure auto-tagging

| Test name contains | Auto-tag assigned |
|---|---|
| `error`, `fail`, `invalid`, `reject`, `raises` | `Negative Test` |
| `empty`, `none`, `null`, `missing`, `not_found` | `Edge Case` |
| `bulk`, `batch`, `list`, `multiple` | `Bulk / Batch` |
| `security`, `auth`, `rate_limit`, `sanitize` | `Security` |
| `async`, `concurrent`, `timeout` | `Async / Concurrency` |
| `create`, `init`, `basic`, `smoke` | `Smoke Test` |
| `parse`, `extract`, `detect`, `transform` | `Parsing / Extraction` |
| `register`, `factory`, `lookup`, `dispatch` | `Registry / Factory` |
| anything else | `Positive Test` |

### Rule 5 — Severity is auto-inferred

| Pattern match | Severity |
|---|---|
| `security`, `auth`, `inject`, `forbidden` | BLOCKER |
| `contract`, `schema`, `interface`, `pipeline` | CRITICAL |
| `parse`, `search`, `query`, `detect` | NORMAL |
| `empty`, `missing`, `smoke`, `basic` | MINOR |
| `error`, `fail`, `invalid`, `reject` | TRIVIAL |

Override at the test level if needed:
```python
@allure.severity(allure.severity_level.CRITICAL)
def test_payment_processed_correctly(self):
    ...
```

### Rule 6 — DB mocking pattern

```python
from unittest.mock import MagicMock

def _make_mock_db(fetchone=None, fetchall=None):
    conn   = MagicMock()
    cursor = MagicMock()
    conn.cursor.return_value.__enter__ = lambda s: cursor
    conn.cursor.return_value.__exit__  = MagicMock(return_value=False)
    if fetchone is not None:
        cursor.fetchone.return_value = fetchone
    if fetchall is not None:
        cursor.fetchall.return_value = fetchall
    return conn, cursor

# Usage:
def test_returns_user_by_id(self):
    conn, cursor = _make_mock_db(fetchone=("user-1", "Alice", "alice@example.com"))
    result = MyStore(conn).get("user-1")
    assert result.name == "Alice"
```

### Rule 7 — Pydantic model validation tests

```python
class TestMyModel:
    def test_requires_name(self):
        with pytest.raises(Exception):
            MyModel()             # missing required field → Pydantic raises

    def test_default_value(self):
        m = MyModel(name="hello")
        assert m.status == "pending"   # default

    def test_custom_values_round_trip(self):
        m = MyModel(name="hello", status="active")
        assert m.name == "hello"
        assert m.status == "active"
```

### Rule 8 — Skip gracefully when optional dependency absent

```python
def test_router_has_routes(self):
    fastapi = pytest.importorskip("fastapi", reason="fastapi not in venv")
    from myapp.api.routes import router
    paths = [r.path for r in router.routes]
    assert "/items" in paths
```

---

## Extending the Allure Metadata Maps

Both maps in `tests/conftest.py` start empty and are filled in as the project grows.

```python
# _SPRINT_DESCRIPTIONS — only needed if you use sprint-* subfolder names.
# Key = what comes after "sprint-" in the folder path.
_SPRINT_DESCRIPTIONS: dict[str, str] = {
    # "1":    "Sprint 1 — Core Abstractions",
    # "AUTH": "Sprint AUTH — Authentication & RBAC",
    # "MEM-1": "MEM-1 — Memory Bank Namespacing",
}

# _FEATURE_NAMES — human-friendly label for each test module.
# Key = the full test filename (WITH "test_" prefix).
# If absent, conftest auto-formats from the filename (e.g. test_payments → "Payments").
_FEATURE_NAMES: dict[str, str] = {
    # "test_payments": "Payments (Stripe integration + retry logic)",
    # "test_auth":     "Auth & RBAC (API key auth, reader/writer/admin roles)",
    # "test_api":      "REST API (routes + request/response validation)",
}
```

Neither map is required. Leave both empty and the conftest will auto-format readable labels from folder and file names.

---

## What the Allure Report Shows

Each test entry in the report includes:

```
Overview panel
├── Title         — humanised from test function name
├── Status        — passed / failed / broken / skipped
├── Severity      — blocker / critical / normal / minor / trivial
├── Tags          — Positive Test, Edge Case, Negative Test, …
├── Parameters    — Sprint: 1 | Class: TestMyStore | Assertions: 4 | Severity: Normal | …
│                    + one chip per fixture with its value
└── Description   — 🔬 Human Title
                     📦 Component | 🏃 Sprint/Area: <label if folder has one>
                     📥 Inputs: fixture names
                     ✅ Expected Behaviour: auto-generated sentence
                     🔍 Evidence in this report

Steps panel
├── 🏗️ Test Context        → context.json
├── 📦 Modules Under Test  → imports.txt
├── 📜 Behaviour Contract  → contract.json
├── 🔎 Assertion Inventory → assertions.txt
├── [test body runs here]
├── ⏱️ Execution Summary   → execution_summary.json
├── 📥 Fixture Snapshot    → fixtures.json  (if fixtures present)
└── 📝 Test Implementation → test_source.py
```

---

## Checklist — When Scaffolding Is Complete

After creating all files, confirm:

- [ ] `pyproject.toml` has correct `name`, `description`, `packages` path
- [ ] `tests/conftest.py` copied verbatim — no simplification
- [ ] `run_tests.sh` is executable (`chmod +x run_tests.sh`)
- [ ] `tests/__init__.py` exists (empty)
- [ ] `tests/test.md` filled out — what is tested + how to run
- [ ] `tests/test_<name>.py` has at least one real test (name matches what is being tested)
- [ ] If subfolders used: each subfolder has its own `test.md` and `test_<name>.py`
- [ ] `.venv` created and `pip install -e ".[dev]"` run
- [ ] `./run_tests.sh` runs without error and opens Allure report

---

## FAQ

**Q: Do I need to add `@allure.epic`, `@allure.feature` etc. decorators to my test files?**  
A: No. The root conftest.py does all of it automatically via `allure.dynamic.*`. You get full Allure enrichment with zero decorators in test files.

**Q: I want subfolders — what names can I use?**  
A: Any name. `tests/auth/`, `tests/sprint-1/`, `tests/MEM-1/`, `tests/api-v2/` all work. If the path contains `sprint-(\w+)` the conftest uses that suffix as the Allure Epic; otherwise it falls back to the module name. Add a nice label to `_SPRINT_DESCRIPTIONS` if you want a human-readable Epic string.

**Q: How do I add a manual step inside a test?**  
A: Use `with allure.step("my step name"):` directly in your test function. These appear alongside the autouse fixture steps.

**Q: Some tests need a real DB, others are mocked. How do I handle this?**  
A: Mark slow/integration tests with `@pytest.mark.integration` and run them separately:
```bash
./run_tests.sh -m integration
./run_tests.sh -m "not integration"   # fast tests only
```
Add `markers = ["integration: tests that need a real DB"]` to `[tool.pytest.ini_options]` in `pyproject.toml`.

**Q: How do I make the Allure report available in CI?**  
A: Use `--no-report` flag (skips `allure open`). Then publish `allure-results/` as a CI artifact or use `allure generate` in a separate CI step.

**Q: What Python version is required?**  
A: Python 3.11+. The `from __future__ import annotations` in conftest.py supports this.
