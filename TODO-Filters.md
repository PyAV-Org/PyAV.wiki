- [ ] Expose options on filter classes.

- [x] Graph.add_buffer(template_frame)
- [x] Graph.add_abuffer(template_frame)
- [ ] Graph.add_sink(template_frame)
- [ ] Graph.add_asink(template_frame)

- [ ] Graph.parse()
    - create FilterContext objects for every newly created filter
    - return inputs/outputs

- [x] FilterContext.push(frame, input=None)
- [x] FilterContext.pull(frame, output=None)

- [x] Graph.push(frame) -> push the frame into the single input, if it exists.
- [x] Graph.pull(frame) -> pull the frame from the single output, if it exists.
- [ ] Graph.process(frame) -> push, followed by pull

- [ ] FilterContext.send_command(cmd, arg)
- [x] FilterContext.{inputs,outputs} -> tuple of FilterPad






