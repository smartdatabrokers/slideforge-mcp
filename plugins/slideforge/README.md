# SlideForge Image to Slide

Turn a picture or PDF of slides into PowerPoint you can edit. Give Claude a screenshot, a photo of a slide, or a deck from
NotebookLM, and get a .pptx back in the same look: text as text, tables as PowerPoint tables, and bar, column, pie and ring
charts with printed numbers as real charts. Photos, logos and icons sit where they were, as pictures you can move or replace.

## How to use it

1. Install the plugin and connect SlideForge under Connectors on the plugin's page. Sign in with your SlideForge account, or
   create one there. New accounts get free slides.
2. Add your picture or PDF to the chat and ask in your own words.

Try:

- "I only have this slide as a screenshot. Can you make it editable in PowerPoint?"
- "This deck is from NotebookLM and I can't edit anything in it. Can you turn it into a normal PowerPoint?"
- "I need this as an editable slide please."

Claude then offers the finished file. Ask for changes in the same chat.

## What is inside

- **One skill**, `slideforge-image-to-slide`: tells Claude when to use SlideForge for a picture or PDF of slides, and how.
- **The SlideForge connector**, `https://api.slideforge.dev/mcp-connectors/`: the same one as in the directory, so people who
  have both see one set of tools.

The plugin installs no programs and holds no scripts or hooks.

## What it sends, and where

- To copy a slide, the picture or PDF you gave Claude is sent to SlideForge at `api.slideforge.dev`. Claude sends the original
  file with a `curl` command and a link that works once, or you drop the file into the SlideForge box in the chat.
- The plugin sends nothing to any other service. Your conversation is not sent.
- The file you sent and the slides made are kept for 30 days and then deleted.

## What it costs

Each slide copied uses two of the free slides a new account starts with, and one slide once you have topped up or have a plan.
A picture that cannot be copied costs nothing.

SlideForge is made by Smart Data Brokers GmbH, Zurich. [Privacy policy](https://slideforge.dev/privacy) ·
[slideforge.dev](https://slideforge.dev) · contact@slideforge.dev
