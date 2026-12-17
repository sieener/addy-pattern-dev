![Patterns.dev Skills](https://res.cloudinary.com/ddxwdqwkr/image/upload/v1770936713/patterns.dev/patterns-cover.webp)

## This fork

`sieener/addyosmani-pattern-dev` is a fork of [PatternsDev/skills](https://github.com/PatternsDev/skills) (taken at `48bf58a`), packaged as one plugin for Claude Code, Codex, Pi and Antigravity.

What changed from upstream:

- **Prefixes.** Each skill's folder and `name` start with its framework: `js-`, `react-` or `vue-`. A name that already started with it keeps it (`react-2026`, `js-performance-patterns`). Every mention was updated: `related_skills`, links, the READMEs and `KEY-DIFFS.md`. The `patterns.dev/...` URLs in each skill's Source list are external and unchanged.
- **Layout.** All 58 skills live in `skills/<name>/SKILL.md`. The framework folders keep only their `README.md` index.
- **Two long skills split.** `js-third-party` and `react-render-optimization` moved their last sections, unchanged, to `references/` files, so each `SKILL.md` stays under the 24000 bytes Antigravity loads.
- **LICENSE.** MIT, credited to patterns.dev, as each skill's header already says. Upstream has none.
- **Manifests.** `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `package.json` and `.antigravity-plugin/plugin.json`.

Install it (release tag `addyosmani-pattern-dev--v1.0.0-sieener.3`):

| CLI | Command |
|-----|---------|
| Claude Code | `claude plugin marketplace add sieener/addyosmani-pattern-dev` then `claude plugin install addyosmani-pattern-dev@sieener-addyosmani-pattern-dev` |
| Codex | `codex plugin marketplace add sieener/addyosmani-pattern-dev` then `codex plugin add addyosmani-pattern-dev@sieener-addyosmani-pattern-dev` |
| Pi | `pi install git:github.com/sieener/addyosmani-pattern-dev` |
| Antigravity | `agy plugin install https://github.com/sieener/addyosmani-pattern-dev` |

To pin the release, use `sieener/addyosmani-pattern-dev#addyosmani-pattern-dev--v1.0.0-sieener.3` for Claude, `--ref addyosmani-pattern-dev--v1.0.0-sieener.3` for Codex, `git:github.com/sieener/addyosmani-pattern-dev@addyosmani-pattern-dev--v1.0.0-sieener.3` for Pi, and `https://github.com/sieener/addyosmani-pattern-dev/tree/addyosmani-pattern-dev--v1.0.0-sieener.3` for Antigravity.

Portable-plugin support:

| Feature | Claude Code | Codex | Pi | Antigravity |
|---------|-------------|-------|----|-------------|
| Skills (58) | yes | yes | yes | yes |
| Commands on PATH | none shipped | none shipped | none shipped | none shipped |
| Hooks | none shipped | none shipped | none shipped | none shipped |
| MCP servers | none shipped | none shipped | none shipped | none shipped |
| Agents | none shipped | none shipped | none shipped | none shipped |

Skills only: the plugin has no commands, hooks, MCP servers or agents, so no CLI has a gap. The `paths` field in each skill's header is read by Claude Code only; the other CLIs list those skills always.

# Patterns.dev Skills

[Agent Skills](https://agentskills.io) for JavaScript, React, and Vue development. From [patterns.dev](https://patterns.dev).

58 individual skills. Install only the patterns you need.

## Quick Start

**By skill name** — install only the specific patterns you want:

```bash
npx skills add sieener/addyosmani-pattern-dev --skill react-hooks-pattern
npx skills add sieener/addyosmani-pattern-dev --skill js-singleton-pattern
npx skills add sieener/addyosmani-pattern-dev --skill vue-composables
npx skills add sieener/addyosmani-pattern-dev --skill react-ai-ui-patterns
```

> Individual `--skill` values use the skill folder name (e.g. `react-hooks-pattern`, `react-ai-ui-patterns`), not the path (`skills/react-hooks-pattern`).

## Manual Installation

Clone the repo and copy the skill directories you want:

```bash
cp -r skills/react-hooks-pattern ~/.cursor/skills/
cp -r skills/js-singleton-pattern ~/.cursor/skills/
cp -r skills/vue-composables ~/.cursor/skills/
```

Works with `.cursor/skills/`, `.claude/skills/`, or `.codex/skills/`.

## [JavaScript Skills](javascript/)

| Skill | Type | Description |
|-------|------|-------------|
| [`js-singleton-pattern`](skills/js-singleton-pattern/SKILL.md) | Design | Share a single global instance throughout our application |
| [`js-observer-pattern`](skills/js-observer-pattern/SKILL.md) | Design | Use observables to notify subscribers when an event occurs |
| [`js-proxy-pattern`](skills/js-proxy-pattern/SKILL.md) | Design | Intercept and control interactions to target objects |
| [`js-prototype-pattern`](skills/js-prototype-pattern/SKILL.md) | Design | Share properties among many objects of the same type |
| [`js-module-pattern`](skills/js-module-pattern/SKILL.md) | Design | Split up your code into smaller, reusable pieces |
| [`js-mixin-pattern`](skills/js-mixin-pattern/SKILL.md) | Design | Add functionality to objects or classes without inheritance |
| [`js-mediator-pattern`](skills/js-mediator-pattern/SKILL.md) | Design | Use a central mediator object to handle communication between components |
| [`js-flyweight-pattern`](skills/js-flyweight-pattern/SKILL.md) | Design | Reuse existing instances when working with identical objects |
| [`js-factory-pattern`](skills/js-factory-pattern/SKILL.md) | Design | Use a factory function in order to create objects |
| [`js-command-pattern`](skills/js-command-pattern/SKILL.md) | Design | Decouple methods that execute tasks by sending commands to a commander |
| [`js-provider-pattern`](skills/js-provider-pattern/SKILL.md) | Design | Make data available to multiple child components |
| [`js-loading-sequence`](skills/js-loading-sequence/SKILL.md) | Performance | Optimize your loading sequence to improve how quickly your app is usable |
| [`js-static-import`](skills/js-static-import/SKILL.md) | Performance | Import code that has been exported by another module |
| [`js-dynamic-import`](skills/js-dynamic-import/SKILL.md) | Performance | Import parts of your code on demand |
| [`js-import-on-visibility`](skills/js-import-on-visibility/SKILL.md) | Performance | Load non-critical components when they are visible in the viewport |
| [`js-import-on-interaction`](skills/js-import-on-interaction/SKILL.md) | Performance | Load non-critical resources when a user interacts with UI requiring it |
| [`js-route-based`](skills/js-route-based/SKILL.md) | Performance | Dynamically load components based on the current route |
| [`js-bundle-splitting`](skills/js-bundle-splitting/SKILL.md) | Performance | Split your code into small, reusable pieces |
| [`js-prpl`](skills/js-prpl/SKILL.md) | Performance | Optimize initial load through precaching, lazy loading, and minimizing roundtrips |
| [`js-tree-shaking`](skills/js-tree-shaking/SKILL.md) | Performance | Reduce the bundle size by eliminating dead code |
| [`js-preload`](skills/js-preload/SKILL.md) | Performance | Inform the browser of critical resources before they are discovered |
| [`js-prefetch`](skills/js-prefetch/SKILL.md) | Performance | Fetch and cache resources that may be requested some time soon |
| [`js-third-party`](skills/js-third-party/SKILL.md) | Performance | Reduce the performance impact third-party scripts have on your site |
| [`js-virtual-lists`](skills/js-virtual-lists/SKILL.md) | Performance | Optimize list performance with list virtualization |
| [`js-compression`](skills/js-compression/SKILL.md) | Performance | Reduce the time needed to transfer scripts over the network |
| [`js-islands-architecture`](skills/js-islands-architecture/SKILL.md) | Rendering | Small, focused chunks of interactivity within server-rendered web pages |
| [`js-view-transitions`](skills/js-view-transitions/SKILL.md) | Rendering | Animate page transitions using the View Transitions API |

## [React Skills](react/)

| Skill | Type | Description |
|-------|------|-------------|
| [`react-hooks-pattern`](skills/react-hooks-pattern/SKILL.md) | Design | Use functions to reuse stateful logic among multiple components |
| [`react-hoc-pattern`](skills/react-hoc-pattern/SKILL.md) | Design | Pass reusable logic down as props to components |
| [`react-compound-pattern`](skills/react-compound-pattern/SKILL.md) | Design | Create multiple components that work together to perform a single task |
| [`react-render-props-pattern`](skills/react-render-props-pattern/SKILL.md) | Design | Pass JSX elements to components through props |
| [`react-presentational-container-pattern`](skills/react-presentational-container-pattern/SKILL.md) | Design | Enforce separation of concerns by separating the view from the application logic |
| [`react-ai-ui-patterns`](skills/react-ai-ui-patterns/SKILL.md) | Design | Design patterns for building AI-powered interfaces like chatbots and assistants |
| [`react-2026`](skills/react-2026/SKILL.md) | Design | Comprehensive guide to building React apps with a modern 2026 stack |
| [`react-client-side-rendering`](skills/react-client-side-rendering/SKILL.md) | Rendering | Render your application's UI on the client |
| [`react-server-side-rendering`](skills/react-server-side-rendering/SKILL.md) | Rendering | Generate HTML to be rendered on the server in response to a user request |
| [`react-static-rendering`](skills/react-static-rendering/SKILL.md) | Rendering | Deliver pre-rendered HTML content that was generated when the site was built |
| [`react-incremental-static-rendering`](skills/react-incremental-static-rendering/SKILL.md) | Rendering | Update static content after you have built your site |
| [`react-streaming-ssr`](skills/react-streaming-ssr/SKILL.md) | Rendering | Stream HTML to the client as it is generated on the server |
| [`react-progressive-hydration`](skills/react-progressive-hydration/SKILL.md) | Rendering | Delay loading JavaScript for less important parts of the page |
| [`react-server-components`](skills/react-server-components/SKILL.md) | Rendering | Server Components compliment SSR, rendering without adding to the JS bundle |
| [`react-selective-hydration`](skills/react-selective-hydration/SKILL.md) | Rendering | Combine streaming server-side rendering with selective hydration |

## [Vue Skills](vue/)

| Skill | Type | Description |
|-------|------|-------------|
| [`vue-components`](skills/vue-components/SKILL.md) | Design | Self-contained modules that couple markup, logic, and styles |
| [`vue-composables`](skills/vue-composables/SKILL.md) | Design | Functions to encapsulate and reuse stateful logic among multiple components |
| [`vue-script-setup`](skills/vue-script-setup/SKILL.md) | Design | Compile-time syntactic sugar for using the Composition API |
| [`vue-state-management`](skills/vue-state-management/SKILL.md) | Design | Manage application level state between components |
| [`vue-provide-inject`](skills/vue-provide-inject/SKILL.md) | Design | Have nested components access data without using props |
| [`vue-dynamic-components`](skills/vue-dynamic-components/SKILL.md) | Design | Dynamically switch between components with the special component element |
| [`vue-async-components`](skills/vue-async-components/SKILL.md) | Performance | Optimize web app performance by asynchronously loading components |
| [`vue-render-functions`](skills/vue-render-functions/SKILL.md) | Design | Create component templates with programmatic JavaScript |
| [`vue-renderless-components`](skills/vue-renderless-components/SKILL.md) | Design | Components that don't render their own markup |
| [`vue-container-presentational`](skills/vue-container-presentational/SKILL.md) | Design | Enforce separation of concerns by separating the view from the application logic |
| [`vue-data-provider`](skills/vue-data-provider/SKILL.md) | Design | Utilize renderless components for managing and providing data |

## How skills differ from patterns.dev documentation

The [patterns.dev](https://patterns.dev) website includes interactive CodeSandbox embeds, animated videos, diagrams, and visual walkthroughs. The skills here are **agent-optimized**, stripped down to just prose and code blocks. No images, no iframes, no visual assets.

For the full visual learning experience, visit [patterns.dev](https://patterns.dev).

If you want a more explicit comparison of positioning and scope, see [KEY-DIFFS.md](KEY-DIFFS.md) for notes on how these skills differ from Vercel's skills approach.

## Resources

- [github.com/PatternsDev/skills](https://github.com/PatternsDev/skills) — source repository
- [patterns.dev](https://patterns.dev) — the full pattern library with interactive examples
- [Agent Skills Specification](https://agentskills.io/specification)
- [Agent Skills Overview](https://agentskills.io)
