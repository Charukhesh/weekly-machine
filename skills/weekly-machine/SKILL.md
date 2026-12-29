---
name: weekly-machine
description: Research and publish The Weekly Machine, a newspaper-style weekly edition on the most important AI and robotics research and breakthroughs, with colour photos, readable on a phone or laptop. Use when asked to make, send or schedule the paper.
---

# The Weekly Machine

A weekly newspaper on AI and robotics research, laid out like a classic broadsheet.

## What goes in
- The important research topics and breakthroughs of the past seven days.
- No fixed number of stories or reading time: more in a big week, fewer in a quiet one.
- A lead story (the biggest breakthrough), then AI, Robotics, one idea explained in plain words, and open questions worth researching.

## Gathering
1. Search arXiv (cs.AI, cs.LG, cs.CL, cs.CV, cs.RO), university and company research blogs, journals and conference announcements for the past seven days.
2. Open every source before writing about it, and link it.
3. Label each item: preprint, peer-reviewed or company announcement.
4. Never invent a story, number, quote or photo. Say "the authors report" for claims nobody else has checked.
5. Read `covered.md` and skip repeats unless there is a real update. Add this week's items to it afterwards.

## Writing
Plain language. Each story says what was done, what was found, why it matters and what is still unproven. The lead gets several paragraphs; others one or two.

## Photos
- Use only images licensed for reuse (public domain or Creative Commons). Credit the author and licence under each.
- Prefer colour. A photo that does not show the story itself is captioned "File photo".
- No suitable photo: leave the figure out. Never use an AI-generated image as a news photo.

## Layout
Copy `template.html` and replace every `{{...}}`. Sections: AI, Robotics, One idea explained, Open questions. It shows columns on a laptop and one column on a phone. Do not copy any real newspaper's name or logo.

## Design rules (keep the page from looking generated)
Based on Anthropic's frontend-design skill.
- White page, black type. Colour comes from the photos, plus one blue for links.
- No coloured label pills, small capital labels, dot-separated lines, arrows, gradients, shadows, rounded cards or emoji.
- Do not colour or italicise a single word in a headline.
- Rules separate stories; they are never decoration.
- Headlines are specific and plain: say what happened. No "X: the Y that changes everything".
- Before sending, look at the page at phone and laptop widths and remove anything that does not help the reader.

## Delivery
- Once a week. On first run, ask the reader for the day, time, time zone and how to receive it.
- Deliver a link or the HTML file, and put the week's top three headlines in the message itself.
- If a search, source or photo failed, say so in the message.
