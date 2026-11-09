# Graph Report - eterna-flow-web  (2026-11-26)

## Corpus Check
- 20 files · ~369,929 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 40 file(s) not represented in the graph (top: .css 20, .eot 5, .ttf 5)
- WARNING: 40 of 115 files seen (35%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 227 nodes · 534 edges · 19 communities (12 shown, 7 thin omitted)
- Extraction: 76% EXTRACTED · 24% INFERRED · 0% AMBIGUOUS · INFERRED: 126 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `e0391964`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- scripts.min.js
- motion-effects.js
- jquery.min.js
- t
- masonry.pkgd.min.js
- $e
- re
- modernizr.custom.js
- EventQueue
- imagesloaded.pkgd.min.js
- x
- typed.2.0.11.min.js
- K
- CLAUDE.md
- .claude/CLAUDE.md

## God Nodes (most connected - your core abstractions)
1. `t` - 24 edges
2. `n()` - 24 edges
3. `n()` - 18 edges
4. `t()` - 18 edges
5. `$e()` - 15 edges
6. `dt()` - 14 edges
7. `y()` - 13 edges
8. `l()` - 13 edges
9. `p()` - 12 edges
10. `d()` - 12 edges

## Surprising Connections (you probably didn't know these)
- `ee()` --indirect_call--> `v()`  [INFERRED]
  wp-includes/js/jquery/jquery.min.js → wp-content/themes/Divi/includes/builder/feature/dynamic-assets/assets/js/motion-effects.js
- `L()` --indirect_call--> `v()`  [INFERRED]
  wp-includes/js/jquery/jquery.min.js → wp-content/themes/Divi/includes/builder/feature/dynamic-assets/assets/js/motion-effects.js
- `y()` --indirect_call--> `B()`  [INFERRED]
  wp-content/themes/Divi/includes/builder/feature/dynamic-assets/assets/js/motion-effects.js → wp-includes/js/jquery/jquery.min.js
- `L()` --indirect_call--> `w()`  [INFERRED]
  wp-includes/js/jquery/jquery.min.js → wp-content/themes/Divi/includes/builder/feature/dynamic-assets/assets/js/motion-effects.js
- `j()` --indirect_call--> `b()`  [INFERRED]
  wp-content/plugins/divi-pixel/vendor/js/jquery.exitintent.min.js → wp-content/themes/Divi/includes/builder/feature/dynamic-assets/assets/js/motion-effects.js

## Import Cycles
- None detected.

## Communities (19 total, 7 thin omitted)

### Community 0 - "scripts.min.js"
Cohesion: 0.12
Nodes (38): a(), Bt(), c(), d(), dt(), Et(), f(), G() (+30 more)

### Community 1 - "motion-effects.js"
Cohesion: 0.29
Nodes (26): j(), k(), a(), b(), c(), d(), f(), g() (+18 more)

### Community 2 - "jquery.min.js"
Cohesion: 0.09
Nodes (11): B(), fe(), Ge(), it(), J(), L(), Le(), N() (+3 more)

### Community 4 - "masonry.pkgd.min.js"
Cohesion: 0.24
Nodes (11): g(), a(), e(), i(), h(), u(), n(), o() (+3 more)

### Community 5 - "$e"
Cohesion: 0.26
Nodes (11): a(), c(), i(), r(), u(), $e(), Ie(), m() (+3 more)

### Community 6 - "re"
Cohesion: 0.40
Nodes (10): ee(), F(), I(), ne(), Q(), re(), te(), U() (+2 more)

### Community 7 - "modernizr.custom.js"
Cohesion: 0.49
Nodes (9): a(), c(), e(), i(), n(), o(), r(), s() (+1 more)

### Community 8 - "EventQueue"
Cohesion: 0.27
Nodes (4): attachResizeEvent(), EventQueue(), getElementSize(), setStyle()

### Community 10 - "imagesloaded.pkgd.min.js"
Cohesion: 0.38
Nodes (3): i(), n(), o()

### Community 11 - "x"
Cohesion: 0.29
Nodes (7): e(), c(), ht(), Pt(), vt(), x(), yt()

### Community 12 - "typed.2.0.11.min.js"
Cohesion: 0.60
Nodes (5): e(), i(), n(), s(), t()

### Community 13 - "K"
Cohesion: 0.67
Nodes (4): Ae(), Be(), K(), Se()

## Knowledge Gaps
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `L()` connect `jquery.min.js` to `motion-effects.js`, `re`?**
  _High betweenness centrality (0.137) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `n()` (e.g. with `a()` and `i()`) actually correct?**
  _`n()` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `scripts.min.js` be split into smaller, more focused modules?**
  _Cohesion score 0.1184939091915836 - nodes in this community are weakly interconnected._
- **Why does `m()` connect `motion-effects.js` to `scripts.min.js`, `masonry.pkgd.min.js`?**
  _High betweenness centrality (0.119) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `n()` (e.g. with `b()` and `d()`) actually correct?**
  _`n()` has 8 INFERRED edges - model-reasoned connections that need verification._
- **Should `jquery.min.js` be split into smaller, more focused modules?**
  _Cohesion score 0.08994708994708994 - nodes in this community are weakly interconnected._
- **Why does `e()` connect `motion-effects.js` to `scripts.min.js`?**
  _High betweenness centrality (0.115) - this node is a cross-community bridge._