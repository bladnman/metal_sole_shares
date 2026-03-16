# Prompt: UI Resurfacing Request, With Architecture and Testing Requirements

I want to completely resurface WordLite. This is not an incremental UI update. I want a 100% rethink of the interface and interaction model.

The challenge is not that I dislike the product's capabilities. In fact, I like most or all of the features. The challenge is that the application seems to have calcified into a specific UI shape, and that shape now overdetermines every new idea. Every attempt to add something creative gets pulled back toward the old shell and the old patterns. I want to break that dynamic.

I do not want a superficial redesign. I want a process and architecture that make it possible to create a meaningfully different UI for the same application.

## Core Request

Help me figure out how to:

1. Identify the durable product behavior and business rules of the application without tying them too tightly to the current UI.
2. Separate those business rules, interaction rules, and feature contracts from the existing shell and presentation layer.
3. Create room for one or more completely different UI shells to exist on top of the same product logic.
4. Preserve the important feature behavior that currently lands through the UI, even if the visual design and layout change radically.
5. Build toward a system where the application can be exercised in a browser for testing and, ideally, eventually supported as a browser-hosted product as well.

## Important Behaviors That Must Survive

Some things may look UI-specific, but I consider them meaningful parts of the product and experience. Those should not be casually discarded just because we are rethinking the interface.

Examples include:

- Slash commands and how they direct lookup behavior.
- The way the app distinguishes different parts of speech, meanings, derivations, or related structures of a word.
- The continuation-chat behavior where a user can keep asking questions about a word or phrase.
- The way different capabilities appear inside different types of lookups or resolutions.
- The general ability to keep pushing deeper inside a result or phrase and continue exploring.

I am open to radically different presentation and flow, but not to losing the important product behavior hiding inside those interactions.

## Architectural Direction

The deeper goal is not just "a new UI." It is to create a cleaner separation between:

- business rules
- product behavior
- interaction contracts
- shell / layout / rendering
- platform-specific integration

That separation should allow the app to be reshelled in different ways without having to re-derive the product from the old interface every time.

In other words: the UI should stop being the place where the product is trapped.

## Browser-First Requirement

I want this system to be exercisable in a browser, even if the production app also runs in Tauri or another desktop wrapper.

That means:

- most or nearly all meaningful interaction and behavior should be testable through browser-visible controls
- browser mode should represent the real product behavior as closely as possible
- platform-specific desktop concerns should be isolated so they do not block product testing
- if mock layers or adapters are needed to achieve that, that is acceptable

This browser-first surface is important for two reasons:

1. It gives us a clean test environment that does not depend on desktop-only controls.
2. It leaves open the possibility that the application could eventually be supported as a real browser-hosted experience.

## Testing Requirement

I want a strong test contract as part of this effort, not as an afterthought.

That means:

- browser-driven tests should be foundational to the abstraction work
- the tests should prove that the product behavior survives as the UI shell changes
- visual or interaction-level coverage should exist where it helps catch regressions in the new shell
- the suite should give confidence that separating business rules from UI has actually worked

Do not treat testing as cleanup. Treat it as one of the core mechanisms that makes the redesign safe.

## Process Expectation

I do not want to rush to the end or jump straight into implementation with the current shell still setting all the terms. I want a thoughtful, systematic approach that makes space for real creativity while protecting the product behavior I care about.

The right work probably includes:

- documenting the product apart from the current UI
- determining which behaviors are durable contracts versus current rendering choices
- creating architectural seams between product logic and presentation
- enabling multiple shell directions rather than forcing a single inherited layout

## Bottom Line

The real ask is:

Help me redesign WordLite so that:

- it is no longer trapped inside its current shell
- its business rules and durable interaction behavior are separated from presentation
- radically new UI directions become possible
- browser-based testing becomes a first-class way to validate the system
- future browser support remains a viable direction rather than an afterthought

This is not a request for a facelift. It is a request to make the product reshellable.
