<Slide title="Click the diagram.">

```mermaid
flowchart LR
  copy["devpage docs"] --> read["Read it"] --> try["Try it today"]
  click copy href "action:copy?text=devpage%20docs" "Copy the command"
  click read href "action:toggle?class=checked" "Mark as done"
  click try href "#17" "Go to the last slide"
```

</Slide>

<Notes delivery="Playful, inviting the audience to try it.">
This diagram is a few lines of text in the slide's file. And it does things.
Click the first box, and the command is copied. Click the second, and it is
checked off. The last one takes you to the end of this talk.
</Notes>
