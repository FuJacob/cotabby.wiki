# How Tabby Works

This page explains the core systems that make Tabby work. For file-level reading order and layer boundaries, see [ARCHITECTURE.md](https://github.com/FuJacob/tabby/blob/main/ARCHITECTURE.md).

## The Suggestion Pipeline

Every suggestion follows this path:

```mermaid
sequenceDiagram
    participant User
    participant InputMonitor
    participant Coordinator as SuggestionCoordinator
    participant Factory as SuggestionRequestFactory
    participant Router as SuggestionEngineRouter
    participant Engine as LLM Engine
    participant Normalizer as SuggestionTextNormalizer
    participant Overlay as OverlayController

    User->>InputMonitor: keyDown
    InputMonitor->>Coordinator: CapturedInputEvent
    Coordinator->>Coordinator: debounce (settle period)
    Coordinator->>Factory: build request from focus snapshot + settings
    Factory-->>Coordinator: SuggestionRequest + prompt preview
    Coordinator->>Router: generateSuggestion(for: request)
    Router->>Engine: dispatch to selected engine
    Engine-->>Router: raw completion text
    Router-->>Coordinator: SuggestionResult
    Coordinator->>Normalizer: clean output
    Normalizer-->>Coordinator: normalized text
    Coordinator->>Overlay: show ghost text at caret
    User->>InputMonitor: Tab
    InputMonitor->>Coordinator: accept event
    Coordinator->>Coordinator: insert via Accessibility API
```

**Key files for this flow:**
- `tabby/Services/Input/InputMonitor.swift` -- global key event tap
- `tabby/App/Coordinators/SuggestionCoordinator+Input.swift` -- event routing
- `tabby/App/Coordinators/SuggestionCoordinator+Prediction.swift` -- generation lifecycle
- `tabby/Support/SuggestionRequestFactory.swift` -- pure request construction
- `tabby/Services/Runtime/SuggestionEngineRouter.swift` -- engine dispatch
- `tabby/Support/SuggestionTextNormalizer.swift` -- output cleanup
- `tabby/App/Coordinators/SuggestionCoordinator+Acceptance.swift` -- Tab insertion

## Focus Tracking

Tabby needs to know which text field is focused, what text is in it, and where the caret is. This all comes from the macOS Accessibility tree.

```mermaid
flowchart LR
    A["FocusTracker<br/>(250ms timer)"] --> B["FocusSnapshotResolver<br/>(AX tree walk)"]
    B --> C["FocusCapabilityResolver<br/>(score candidates)"]
    C --> D["AXTextGeometryResolver<br/>(caret rect)"]
    D --> E["FocusSnapshot<br/>(published)"]
```

**Why polling, not events?** AXObserver notification delivery is inconsistent across host apps. A single polling loop gives predictable eventual consistency: every tick re-reads the frontmost focused element and repairs stale state within one interval.

**Key files:**
- `tabby/Services/Focus/FocusTracker.swift` -- the polling loop
- `tabby/Services/Focus/FocusSnapshotResolver.swift` -- AX tree traversal
- `tabby/Support/FocusCapabilityResolver.swift` -- field scoring
- `tabby/Services/Focus/AXTextGeometryResolver.swift` -- caret position

## Two Engines, One Interface

Tabby supports two generation backends behind the `SuggestionGenerating` protocol:

| Engine | Backend | Requires |
|--------|---------|----------|
| **Apple Intelligence** | `FoundationModels` framework | macOS 26+, supported hardware |
| **Open Source** | llama.cpp via `llama.swift` | Any Apple Silicon Mac, downloaded GGUF model |

`SuggestionEngineRouter` dispatches to the selected engine. Both engines implement `SuggestionGenerating`:

```swift
protocol SuggestionGenerating: AnyObject {
    func generateSuggestion(for request: SuggestionRequest) async throws -> SuggestionResult
    func resetCachedGenerationContext() async
}
```

If Apple Intelligence fails (e.g., unsupported locale), the router automatically falls back to the open-source engine.

**Key files:**
- `tabby/Models/SuggestionSubsystemContracts.swift` -- protocol definitions
- `tabby/Services/Runtime/SuggestionEngineRouter.swift` -- routing logic
- `tabby/Services/Runtime/LlamaSuggestionEngine.swift` -- llama.cpp path
- `tabby/Services/Runtime/FoundationModelSuggestionEngine.swift` -- Apple Intelligence path

## Where State Lives

| Owner | What it holds | File |
|-------|---------------|------|
| `TabbyAppEnvironment` | Composition root -- builds all services once | `tabby/App/Core/TabbyAppEnvironment.swift` |
| `SuggestionCoordinator` | Pipeline orchestration, published debug state | `tabby/App/Coordinators/SuggestionCoordinator.swift` |
| `SuggestionSettingsModel` | User preferences, publishes via Combine | `tabby/Models/SuggestionSettingsModel.swift` |
| `FocusTracker` | Latest focus snapshot | `tabby/Services/Focus/FocusTracker.swift` |

## Safe Change Order

When modifying the suggestion pipeline, prefer changes in this order:

1. **`Support/`** -- pure helpers, no dependencies, easy to test
2. **`Models/`** -- value types and protocol contracts
3. **`Services/`** -- side-effectful boundaries
4. **`App/Coordinators/`** -- orchestration
5. **`UI/`** -- presentation

See [ARCHITECTURE.md](https://github.com/FuJacob/tabby/blob/main/ARCHITECTURE.md) for the full reading order.
