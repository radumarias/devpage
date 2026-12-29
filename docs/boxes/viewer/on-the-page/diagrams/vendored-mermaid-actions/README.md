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
imports it on a page that holds an action, and never on any other.

One of its functions is used: `run`, which reads an `action:` address and
calls the action it names. The three actions, `copy`, `toggle` and `show`, are
the library's own; the click, and the line saying what happened, are the page
script's.

**What pele does to the target.** pele leaves out a target whose scheme it
isn't told to keep, and decodes the ones it keeps. The
[diagram engine](../README.md#the-diagram-engine) has it keep `action:`, and
puts each action in the drawing as it was written (`DRAW` in
`core/src/diagrams.rs`).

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
