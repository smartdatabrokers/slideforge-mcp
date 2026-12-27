# SlideForge: Image, Screenshot and PDF to PowerPoint Slides

Turn a picture or PDF of slides into PowerPoint you can edit. Give Claude a screenshot, a photo of a slide, or a deck from
NotebookLM, and get a .pptx back in the same look: text as text, tables as PowerPoint tables, and bar, column, pie and ring
charts with printed numbers as real charts. Photos, logos and icons sit where they were, as pictures you can move or replace.

## How to use it

1. Install the plugin. Then, on the plugin's page, click "Connect" (or "Finish setup") next to SlideForge and sign in, or create
   an account there. New accounts get free slides. Without this step Claude cannot reach SlideForge.
2. Ask in your own words. Claude opens a SlideForge box in the chat.
3. Drop your picture or PDF into that box. The editable slide appears there within seconds, ready to download.

A file you have already attached to the chat has to go into the box too: Claude does not pass attachments on.

Try:

- "I only have this slide as a screenshot. Can you make it editable in PowerPoint?"
- "This deck is from NotebookLM and I can't edit anything in it. Can you turn it into a normal PowerPoint?"
- "I need this as an editable slide please."

Ask for changes in the same chat.

## What is inside

- **One skill**, `slideforge-image-to-slide`: tells Claude when to use SlideForge for a picture or PDF of slides, and how.
- **The SlideForge connector**, `https://api.slideforge.dev/mcp-connectors/`: the same one as in the directory, so people who
  have both see one set of tools.

The plugin installs no programs and holds no scripts or hooks.

## What it sends, and where

- The picture or PDF you drop into the SlideForge box goes to SlideForge at `api.slideforge.dev`. Nothing is sent before you
  drop it.
- Claude runs no commands for this.
- The plugin sends nothing to any other service. Your conversation is not sent.
- The file you sent and the slides made are kept for 30 days and then deleted.

## What it costs

Each slide copied uses two of the free slides a new account starts with, and one slide once you have topped up or have a plan.
A picture that cannot be copied costs nothing.

SlideForge is made by Smart Data Brokers GmbH, Zurich. [Privacy policy](https://slideforge.dev/privacy) ·
[slideforge.dev](https://slideforge.dev) · contact@slideforge.dev
