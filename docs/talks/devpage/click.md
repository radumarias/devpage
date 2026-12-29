<Slide title="Click the diagram.">

```mermaid
flowchart LR
  install["Install it"] --> run["Run it"] --> read["Read it"]
  click install href "action:copy?text=cargo%20install%20devpage%20--locked" "Copy the command"
  click run href "action:copy?text=devpage%20docs" "Copy the command"
  click read href "action:toggle?class=checked" "Mark as done"
```

</Slide>

<Notes delivery="Playful, inviting the audience to try it.">
This diagram is a few lines of text in the slide's file. And it does things.
Click one of the first two boxes, and its command is copied. Click the last
one, and it is checked off. You can put this in any page.
</Notes>
