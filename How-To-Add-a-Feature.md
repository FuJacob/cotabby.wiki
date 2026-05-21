# How To Add a Feature

Concrete patterns for the two most common contribution shapes. Each step names the exact file to modify.

## Pattern A: Add a New Setting

Example: adding a toggle that affects suggestion generation (like the clipboard context toggle).

**Step 1 -- Add the stored property**

In `tabby/Models/SuggestionSettingsModel.swift`, add:
- A `@Published` property for the new setting
- A persistence key and load/save logic in `init` / `persist()`
- A public setter method (e.g., `setMyNewSetting(_:)`)

**Step 2 -- Add it to the snapshot**

In `tabby/Models/SuggestionEngineModels.swift`, add the field to `SuggestionSettingsSnapshot`. This is the immutable value type that the coordinator and evaluator consume. Update `snapshotPublisher` in the settings model to include the new field.

**Step 3 -- Wire it into request construction**

In `tabby/Support/SuggestionRequestFactory.swift`, use the new snapshot field when building `SuggestionRequest`. This is where setting values become request parameters.

**Step 4 -- Update the prompt (if needed)**

If the setting affects what the model sees:
- Open Source: `tabby/Support/LlamaPromptRenderer.swift`
- Apple Intelligence: `tabby/Support/FoundationModelPromptRenderer.swift`

**Step 5 -- Add UI**

Add a toggle or picker in `tabby/UI/SettingsView.swift` and/or `tabby/UI/MenuBarView.swift`. Follow the existing binding pattern (see `clipboardContextEnabledBinding` in `MenuBarView` for reference).

**Step 6 -- Add tests**

Add assertions in `tabbyTests/`. Follow the patterns in:
- `SuggestionAvailabilityEvaluatorTests.swift` for gating logic
- `ModelAndPresentationValueTests.swift` for snapshot/display value checks

**Reference:** The clipboard context setting follows this exact shape across the codebase.

## Pattern B: Add a Gating Rule

A gating rule decides whether Tabby should generate a suggestion in a given context. These live in `tabby/Support/SuggestionAvailabilityEvaluator.swift` and are pure functions with no dependencies.

**Step 1 -- Add the check**

In `SuggestionAvailabilityEvaluator.disabledReason()`, add your condition. Return a user-facing string explaining why Tabby is disabled, or fall through to the next check.

If the rule needs a helper (e.g., detecting a category of apps), create a new file in `tabby/Support/` for the pure detection logic.

**Step 2 -- Add tests**

In `tabbyTests/SuggestionAvailabilityEvaluatorTests.swift`, add tests for:
- The rule firing when it should
- The rule not firing for unrelated contexts
- Priority ordering against other rules (e.g., global-off wins over your rule)

**Step 3 -- Update the menu bar (if needed)**

If your rule affects the per-app toggle in `tabby/UI/MenuBarView.swift`, update the `controlsSection` guard to reflect the new condition.

**Reference:** PR [#127](https://github.com/FuJacob/tabby/pull/127) added terminal app blocking following exactly this pattern: `TerminalAppDetector.swift` (pure helper) + evaluator check + menu bar guard + tests.

## General Tips

- **Build and type-check frequently:** `xcodebuild -scheme tabby -destination 'platform=macOS' build`
- **Run SwiftLint before committing:** `swiftlint lint --quiet`
- **Test files go in `tabbyTests/`** and must be registered in `tabby.xcodeproj/project.pbxproj` (the `tabby/` directory auto-discovers files, but `tabbyTests/` uses manual groups)
- **Read the file you're modifying** before editing -- the file-level `///` comments explain design intent
