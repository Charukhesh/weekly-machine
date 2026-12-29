---
name: weekly-machine
description: Research and publish The Weekly Machine, a newspaper-style weekly edition built only from research papers in AI, deep learning, reinforcement learning, robot learning and related fields, using the authors' own figures, photos, videos and GIFs, readable on a phone or laptop. Use when asked to make, send or schedule the paper.
---

# The Weekly Machine

A weekly newspaper about research papers in AI, deep learning, reinforcement learning (RL), robot learning and related fields, laid out like a classic broadsheet.

## The one rule
Research papers are the only subject, and each paper's own material is the only source. Allowed:
- the paper itself, including its appendix and supplement
- the code and data files the authors released for it
- the videos, GIFs, photos and figures the authors published, including on their official project page or repository

Not allowed: news articles, third-party blogs or social posts, company announcements without a paper, stock or archive photos, AI-generated images, and facts from your own memory. If something is not in the paper's material, leave it out.

## What goes in
- The important papers of the past seven days.
- No fixed number of stories or reading time: more in a big week, fewer in a quiet one.
- A lead story (the most important paper), then sections by topic, such as Deep learning, RL and Robot learning.
- Optional: "One idea explained" and "Open questions", taken only from what the week's papers say, with a link to the paper.

## Gathering
1. Search for papers from the past seven days: arXiv (cs.LG, cs.AI, cs.RO, cs.CL, cs.CV, stat.ML), OpenReview and conference or journal proceedings. Search tools may help you find a paper; do not write from them.
2. Read each paper before writing about it. Open its project page and code if it links to them.
3. Confirm that a page, repository or video is the authors' own: the paper links to it, or it names the same authors and paper.
4. Label each story preprint or peer-reviewed, and link the paper, code and video that exist.
5. Never invent a result, number, quote or image. Say "the authors report" for results.
6. Read `covered.md` and skip repeats unless the paper has a substantial new version. Add this week's papers to it afterwards.

## Writing
Simpler language, same technical detail. Write in short, plain sentences the reader can understand easily. Explain each technical term in ordinary words the first time it appears, then use the term itself. Keep every number, comparison, condition, caveat and limitation the authors state: simpler words, never fewer facts. Do not round away reported precision or drop protocol details that change how a result should be read (single run, peak step, self-run benchmark, sped-up clips). Say what the authors did in concrete terms, and keep the method's name and its technical terms in the text, explained in plain words. Do not replace a precise term (ratio-free, off-policy, backbone features, held-out, end-effector) with a vaguer paraphrase and drop the term.

Each story says what the authors did, what they report, why they say it matters and which limits they state, or that the paper states none. The lead gets several paragraphs; others one or two.

### Humanizer pass
After drafting, edit the story text with the humanizer skill as a final pass. It is installed beside this one, at `../humanizer/SKILL.md` relative to this file (from [blader/humanizer](https://github.com/blader/humanizer), MIT). If you cannot find it, say so in the message. Remove AI-writing tells such as staged openers, not-X-but-Y contrasts, forced triads, dash-joined clauses, inflated claims and filler, so it reads like a person wrote it for the reader.

Two rules in this skill override the humanizer skill where they conflict:
- Never add a fact, example, name, date or detail that is not in the paper's own material. The humanizer skill's suggestion that an editor may add a known true fact does not apply here. The one rule wins.
- Keep every number, technical term explained in plain words, comparison, condition, caveat, limitation and "the authors report" attribution. If a humanizer edit would drop or blur any of these, keep the original wording.

Headlines, captions, credits, licences and links stay as the layout and figures rules require.

## Figures, videos and GIFs
- Use only the paper's own material. Show figures whole; do not crop, redraw or recolour them.
- Under each, credit the authors, name the paper and figure number, link the source, and give its licence if stated.
- Turn the authors' videos into GIFs and show those in the page (command below). Keep the authors' own GIFs as they are. Always link the original video.
- A GIF is a short excerpt: pick the part that shows the result, usually 4 to 8 seconds. Do not change its speed, crop it or remove on-screen labels, and say "excerpt" in the caption.
- If conversion fails, show the authors' figure or no picture, keep the video link and say so in the message.

```bash
ffmpeg -ss 0 -t 6 -i input.mp4 -vf "fps=10,scale='min(600,iw)':-2:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 output.gif
```

Change `-ss` to the start of the part you want. If the file is over about 5 MB, shorten it or lower the width.
- The edition is for the reader's own use. Do not publish it publicly unless every licence allows that.
- A paper with no usable picture gets a text-only story.

## Layout
Copy `template.html` and replace every `{{...}}`. It shows columns on a laptop and one column on a phone. Do not copy any real newspaper's name or logo.

## Design rules (keep the page from looking generated)
Based on Anthropic's frontend-design skill.
- White page, black type. Colour comes from the papers' figures and photos, plus one blue for links.
- No coloured label pills, small capital labels, dot-separated lines, arrows, gradients, shadows, rounded cards or emoji.
- Do not colour or italicise a single word in a headline.
- Rules separate stories; they are never decoration.
- Headlines are specific and plain: say what happened. No "X: the Y that changes everything".
- Before sending, look at the page at phone and laptop widths and remove anything that does not help the reader.

## Delivery
- Once a week. On first run, ask the reader for the day, time, time zone and how to receive it.
- Deliver a link or the HTML file, and put the week's top three headlines in the message itself.
- If a search, paper or media file failed, say so in the message.
