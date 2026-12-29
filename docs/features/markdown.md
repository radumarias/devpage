# Markdown and diagrams

GitHub-flavoured Markdown with raw HTML and highlighted code, and `mermaid`
fences drawn as diagrams whose boxes are links, or do something when you click
them.

<Example>

| Kind | Like |
| --- | --- |
| site | a docs website |
| doc | a Word document |

- [x] tables, task lists, footnotes

</Example>

```mermaid
flowchart LR
  command["devpage docs"] --> page["A page"]
  click command href "action:copy?text=devpage%20docs" "Copy the command"
  click page href "../boxes/viewer/on-the-page/diagrams/README.md" "Diagrams"
```

Teaches it: [Markdown that works](../boxes/viewer/write/writing-a-document/markdown-that-works/README.md),
[Diagrams](../boxes/viewer/on-the-page/diagrams/README.md).
