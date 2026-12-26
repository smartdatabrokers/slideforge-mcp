---
name: slideforge-image-to-slide
description: Turn a picture of a slide into an editable PowerPoint slide with SlideForge. Use when the source is a screenshot, a photo or image of a slide, a NotebookLM or Gemini slide, or a PDF whose pages are pictures (a NotebookLM deck, scanned slides), and the user wants it back as an editable slide, deck or PowerPoint (.pptx), for example "turn this screenshot into an editable slide", "convert this image to a slide", "recreate this slide", "make this PDF editable". SlideForge's image_to_slide tool reads the picture and returns a .pptx in a few seconds, with text as text, tables as PowerPoint tables, and bar, column, pie and ring charts with printed numbers as real charts. Not for a PDF whose text can be selected, for writing new slides from notes, or for changing a .pptx that is already editable.
---

# Picture of a slide to editable PowerPoint

1. Find the SlideForge connector's `image_to_slide` tool (load it with tool search if only its name is listed). Call it
   with the picture's file name.
2. The answer holds a one-time upload link and a ready command. If your shell can reach the address, send the original
   file with that command, then run the result command to get the finished .pptx and a preview.
3. If the shell cannot reach the address, tell the user to drop the file into the SlideForge box shown in the chat.
4. Give the user this .pptx. It is their slide in its own look, ready to edit.
5. Say in a sentence what they can edit; if a part was kept as a picture, name it there. Offer to change anything they
   would like different, and make changes in this file.

A PDF or several pages come back as one deck. The answer says how many slides of the user's SlideForge balance it used.
If the pages already hold text, this tool is not needed: do the task another way.
If the SlideForge connector is not connected, say so and do the task another way.
