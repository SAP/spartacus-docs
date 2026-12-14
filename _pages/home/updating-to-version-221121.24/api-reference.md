---
title: Public API Change Reference for Spartacus 221121.24
permalink: /api-reference-221121-24/
---

Use this index to find changes affecting a custom subclass, component or direct TypeScript API consumer. It compares the public package exports in Spartacus 221121.22.0 with the Angular 22 source used for this guide, including protected extension members.

## Download the Index

- [CSV for filtering in a spreadsheet]({{ site.baseurl }}/assets/downloads/221121.24/public-api-changes.csv)
- [JSON with comparison metadata and declarations]({{ site.baseurl }}/assets/downloads/221121.24/public-api-changes.json)

The JSON identifies both source commits. Use the public declarations of your selected release patch when applying a change.

## Find an Affected API

Filter by `importPath` and `symbol`, then by `member` if needed. For example, search `@spartacus/storefront` / `MediaComponent` / `loaded` to find the EventEmitter → OutputEmitterRef change.

| Field | Meaning |
| --- | --- |
| `importPath` | Public package entrypoint used by the customer import |
| `symbol` and `member` | Class, export or extension member |
| `kind` | Constructor, signal API, removal or another declaration change |
| `beforeType` / `afterType` | Explicit source type or current resolved type, when available |
| `before` / `after` | Declarations for reviewing arguments, modifiers, aliases and signal factories |
| `action` | Manual review or conditional schematic migration |
| `migration` | Relevant Spartacus migration, when applicable |
| `guide` | Documentation page explaining how to adapt the API |

An empty `after` constructor declaration means the class no longer declares an explicit constructor. Check its inherited signature before choosing the replacement `super()` call. A null type means the type is not represented in the index; read the declaration and target package types.

## Interpret the Automation Column

`Conditional schematic migration` means the constructor has a matching migration record. The actual customer class must still meet the matching rules. Overloads, indirect inheritance, custom tokens and provider identity can require manual changes. See [Customer Code Migration]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/customer-code-migration.md %}).

For removals, the named cleanup migration adds review comments. It does not implement the replacement, and a migration record does not guarantee detection of copied templates or dynamic access. Use [Removed APIs]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/removed-apis.md %}) for the adaptations.

## Use the Index With the Guides

The comparison records declaration changes; their count is not a count of independent breaking changes. Private members and method bodies are excluded. Formatting and property-initializer-only changes are filtered, but inheritance and semantic compatibility still require review.

For the common migration patterns, use:

- [Signal Inputs, Outputs and Queries]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/signal-api-changes.md %})
- [Dynamic Component Creation]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/technical-changes.md %}#dynamic-component-creation)
- [Specialized Dependencies]({{ site.baseurl }}{% link _pages/home/updating-to-version-221121.24/specialized-di.md %})

Build and type-check customer code after applying changes. The index helps locate affected APIs; application tests verify that the customization still behaves correctly.
