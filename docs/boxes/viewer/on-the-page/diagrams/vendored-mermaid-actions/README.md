---
page-type: mechanism
---
# The vendored mermaid-actions library

What mermaid-actions is in devpage — a third-party JavaScript module copied
into the repository that runs a diagram node's action in the browser — where
it came from, its licence, how devpage calls it, and how to upgrade it. It
sits under [Diagrams](../README.md), which says
[how to write an action](../README.md#nodes-that-do-something), for someone
about to replace the module or change what an action does.

## What is in the repository

| File | What it is |
| --- | --- |
| `core/assets/vendor/mermaid-actions.js` | The library: one ES module with no dependencies, unminified and unchanged. |
| `core/assets/vendor/mermaid-actions.LICENSE` | Its licence: Apache 2.0. |

It is `mermaid-actions/mermaid-actions.js` of
[xoriors/experimental](https://github.com/xoriors/experimental/tree/main/mermaid-actions)
at commit `162697a`; the licence is that repository's own. The library has no
version numbers, so the commit is its version.

## How devpage uses it

`core/build.rs` builds the module into the binary, and devpage serves it at
its content address — see
[built-in assets](../../../write/writing-a-document/serving-pages/README.md#built-in-assets).
The [page script](../../../write/writing-a-document/live-updates/page-script/README.md#diagram-actions)
imports it once a page with an action is shown, and never on any other page.

Three of its functions are used: `run`, which reads an `action:` address and
calls the action it names; `nodeIdOf`, which finds the node a link is in by
the `data-id` pele writes; and `toaster`, which shows the line saying what
happened. The three actions, `copy`, `toggle` and `show`, are the library's
own. It exports more — a click handler, and a reader of `click` lines for
renderers that drop their targets — which devpage doesn't call: its page
script has the click, and pele keeps the target.

**What pele does to the target.** pele leaves a target out unless its scheme
is one it is told to keep, so the [diagram engine](../README.md#the-diagram-engine)
adds `action` to the four pele keeps by itself: `http`, `https`, `mailto` and
`tel`. It also decodes a target's `%xx`, which would end the text of
`action:copy?text=a%26b` at its `&`; the engine passes an action's `%` through
pele as a private-use character and puts it back in the link.

**What devpage adds.** An action finds an element by the id its file gives it.
In a doc of several chapters the page's ids carry the chapter's name, so the
page script looks an id up in the node's own page, chapter or slide, with and
without that name. The looks — a checked node, the element shown, the message
— are in `core/assets/style.css`, in the theme's tokens.

## Upgrading it

<Steps>

1. Replace the files
   Copy `mermaid-actions.js` from its repository, and the repository's
   `LICENSE` over `mermaid-actions.LICENSE`, both unchanged.

2. Rebuild devpage and run the page script's tests

   $ npm run check -- --explain
   $ npm run check

3. Update this page's commit, and the
   [table of actions](../README.md#nodes-that-do-something) if they changed

</Steps>
