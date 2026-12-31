---
title: Ripple Changelog
description: Release history of Doppar Ripple 4.x, generated from the doppar/ripple GitHub releases
meta:
  - name: keywords
    content: changelog, release history, doppar 4.x, ripple
---

## Changelog

Every tagged release of [`doppar/ripple`](https://github.com/doppar/ripple) in the 4.x line, newest first. Use the package selector above to switch between the framework and first-party packages. For the big picture of what changed between major versions, see the [Release Notes](/versions/4.x/releases).

## v4.1.1

_Released December 31, 2026_ · [View on GitHub](https://github.com/doppar/ripple/releases/tag/v4.1.1)

* fix: render cache with closures by [@techmahedy](https://github.com/techmahedy) in [#17](https://github.com/doppar/ripple/pull/17)

## v4.1.0

_Released December 30, 2026_ · [View on GitHub](https://github.com/doppar/ripple/releases/tag/v4.1.0)

* Render once per update and bind to array keys by [@techmahedy](https://github.com/techmahedy) in [#16](https://github.com/doppar/ripple/pull/16)

## v4.0.2

_Released December 23, 2026_ · [View on GitHub](https://github.com/doppar/ripple/releases/tag/v4.0.2)

* Feat/package discovery by [@techmahedy](https://github.com/techmahedy) in [#15](https://github.com/doppar/ripple/pull/15)

## v4.0.1

_Released November 20, 2026_ · [View on GitHub](https://github.com/doppar/ripple/releases/tag/v4.0.1)

* Fail closed when no state signing key is configured by [@abdulmajidcse](https://github.com/abdulmajidcse) in [#13](https://github.com/doppar/ripple/pull/13)
* ci: test on PHP 8.6 by [@techmahedy](https://github.com/techmahedy) in [#14](https://github.com/doppar/ripple/pull/14)

## v4.0.0

_Released October 31, 2026_ · [View on GitHub](https://github.com/doppar/ripple/releases/tag/v4.0.0)

* fix: patch correctness, request ordering, event delivery, query-string history and docs drift by [@techmahedy](https://github.com/techmahedy) in [#1](https://github.com/doppar/ripple/pull/1)
* Enhance data binding and validation handling by [@xentixar](https://github.com/xentixar) in [#2](https://github.com/doppar/ripple/pull/2)
* Introduce `ripple` helper function for simplified component mounting by [@xentixar](https://github.com/xentixar) in [#3](https://github.com/doppar/ripple/pull/3)
* feat: introduce ripple_scripts() to replace \Doppar\Ripple\Facade\Ripple::scripts() by [@rrr63](https://github.com/rrr63) in [#4](https://github.com/doppar/ripple/pull/4)
* Fix bind and validation timing, add ripple:submit, and show a progress bar on soft navigation by [@xentixar](https://github.com/xentixar) in [#5](https://github.com/doppar/ripple/pull/5)
* Document src with Doppar-style PHPDoc blocks by [@abdulmajidcse](https://github.com/abdulmajidcse) in [#6](https://github.com/doppar/ripple/pull/6)
* readme update by [@techmahedy](https://github.com/techmahedy) in [#7](https://github.com/doppar/ripple/pull/7)
* updated dev-main branch 1.x to 4.x-dev to follow doppar release convention by [@techmahedy](https://github.com/techmahedy) in [#8](https://github.com/doppar/ripple/pull/8)
* Harden upload and lazy endpoints by [@abdulmajidcse](https://github.com/abdulmajidcse) in [#9](https://github.com/doppar/ripple/pull/9)
* Add Doppar org workflows, community health files and CHANGELOG by [@techmahedy](https://github.com/techmahedy) in [#10](https://github.com/doppar/ripple/pull/10)
* Skip updating/updated hooks for bound fields that did not change by [@techmahedy](https://github.com/techmahedy) in [#11](https://github.com/doppar/ripple/pull/11)
* Harden client state writes, state signatures and soft navigation by [@abdulmajidcse](https://github.com/abdulmajidcse) in [#12](https://github.com/doppar/ripple/pull/12)
