---
name: slideforge-image-to-slide
description: Turn a picture of a slide into an editable PowerPoint slide with SlideForge. Use when the source is a screenshot, a photo or image of a slide, a NotebookLM or Gemini slide, or a PDF whose pages are pictures (a NotebookLM deck, scanned slides), and the user wants it back as an editable slide, deck or PowerPoint (.pptx), for example "turn this screenshot into an editable slide", "convert this image to a slide", "recreate this slide", "make this PDF editable". SlideForge's image_to_slide tool reads the picture and returns a .pptx in a few seconds, with text as text, tables as PowerPoint tables, and bar, column, pie and ring charts with printed numbers as real charts. Not for a PDF whose text can be selected, for writing new slides from notes, or for changing a .pptx that is already editable.
---

# Picture of a slide to editable PowerPoint

The user hands the file to SlideForge in an upload box in the chat. You open the box; the slide comes back in it.

1. Find the SlideForge connector's `image_to_slide` tool (load it with tool search if only its name is listed) and call it
   without `data`. An upload box appears in the chat. No such tool: see "SlideForge is not connected" below.
2. Tell the user in one or two sentences: please drop the picture or PDF into the SlideForge box, also if it is already
   attached here, because an attached file does not reach SlideForge by itself; the editable slide then appears in the box
   within seconds, as a PowerPoint file they can save.
3. End your answer there. The next step is the user's, and nothing is reported to you when the file is dropped.
4. When the user writes again, look the slide up with `manage_account`, action `job` and the `job_id_after_the_drop` from
   step 1.
   - Finished: give them the .pptx from the answer.
   - Still running: say so and look again after a short while; a deck takes about 2.5 seconds a slide.
   - Failed: tell them the reason it gives.
   - Not found: no slide was made. Either nothing was dropped yet, or the box refused the file and shows why, which only
     the user can see. Ask which it is. After a refusal the box is used up: call `image_to_slide` again for a new one.
5. The slide is the picture in its own look, ready to edit. If the user asks for changes, make them in this file.

The box takes one file and stays open for 30 minutes. All pages of a PDF or .pptx come back as one deck. For several
separate pictures, open one box for each. The box shows the slides used.

- **No box in this app** (a terminal, for example): the user can turn the picture into a slide on SlideForge's own website, on
  its page "Image to PowerPoint".
- **SlideForge is not connected** (the tool cannot be found, or it asks for a sign-in): the plugin is installed, but its
  connector still needs one step from the user. Do not start rebuilding the slide. Tell them: open Customize, then Plugins,
  then SlideForge; click "Connect" or "Finish setup"; sign in, or create an account, which comes with free slides; then
  write here again, in a new chat if SlideForge is still missing in this one. In a company account an owner may have to add
  the connector first. If they would rather not connect it, do the task another way.
- **The user would rather not upload it again**, or the pages already hold text: say so in a few words and do the task
  another way.
