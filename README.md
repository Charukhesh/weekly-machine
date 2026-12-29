# The Weekly Machine

An agent skill that reads the week's most important research papers in AI, deep learning, RL, robot learning and related fields, and publishes them as a newspaper-style web page, readable on a phone or laptop.

![Design proof](docs/preview.jpg)

*Layout proof only, not a real edition. Real editions use only material from research papers and their authors. Photos: NASA/JPL-Caltech and NASA/JPL-Caltech/MSSS.*

Also listed on Agensi as a free skill: [agensi.io/skills/weekly-machine](https://www.agensi.io/skills/weekly-machine).

## Instructions for the agent

If you were given this repository, do this:

1. Read [`skills/weekly-machine/SKILL.md`](skills/weekly-machine/SKILL.md) and follow it. It is the source of truth.
2. Install it: copy the `skills/weekly-machine` and `skills/humanizer` folders into your skills directory (for example `~/.agents/skills/` or `~/.claude/skills/`). The humanizer skill, from [blader/humanizer](https://github.com/blader/humanizer) under the MIT licence, is the final writing pass. If you cannot install skills, keep the files and follow them directly.
3. Ask the reader for the delivery day, time, time zone and channel (email or chat).
4. Make a test edition covering the past seven days and send it.
5. After the reader approves it, schedule it weekly.
6. Say plainly anything you could not do.

### What you need

- Web access to papers, their code and their project pages
- `ffmpeg`, to turn the authors' videos into GIFs
- The ability to write an HTML file and send it or share a link
- A scheduler for the weekly run
- Somewhere to keep `covered.md` and the edition number between runs

### Making an edition

**The one rule:** every story is about a research paper, and uses only the paper, its released code and files, and the figures, photos, videos and GIFs its authors published. No news articles, third-party blogs, stock photos, AI-generated images or facts from memory.

1. **Find** papers from the past seven days (arXiv, OpenReview, proceedings).
2. **Read** each paper, and open its project page and code.
3. **Choose** what matters. There is no fixed number of stories.
4. **Write** in simpler language without losing technical detail: short plain sentences, each technical term explained in ordinary words on first use, and every number, condition, caveat and limitation kept. Each story says what the authors did, what they report, why they say it matters and which limits they state. Then run the humanizer skill over the text as a final pass, removing AI-writing tells. Never add a fact that is not in the paper's own material, and never drop a number, term or caveat for style.
5. **Show** the authors' own figures and GIFs, converting their videos to short GIFs, credited and linked to the original.
6. **Fill** [`template.html`](skills/weekly-machine/template.html). Replace every `{{...}}`, repeat blocks as needed, and escape text taken from the web.
7. **Check** the page at phone and laptop widths. No `{{` should remain, and every link and media file should load.
8. **Deliver** it with the top three headlines in the message, then update `covered.md`.

### Where each part goes in the template

| Part | Block |
|---|---|
| Most important paper | `front`, the large article |
| One or two shorter stories | `side` |
| Deep learning, RL, Robot learning and other topics; optional One idea explained and Open questions | one `section` each |

Every block links its paper. A paper with no usable picture gets no figure.

## Prompt to give your agent

```text
Read the README in this repository and set up The Weekly Machine for me.
Make a test edition first, then schedule it every [day] at [time] [time zone],
delivered [by email to my address / in chat].
```

## Status

The layout has been checked at phone and laptop widths. A full test edition has been produced end to end, approved, and scheduled weekly, with the simpler-language and humanizer rules above added from that run.

## Support

If you like this skill, please star this repository and share it. Please also support my [Agensi page](https://www.agensi.io/creators/charukhesh) and check out my other skills there.

## Contributing

Pull requests are open to anyone who genuinely wants to improve this product.

## Credits

Design rules draw on Anthropic's [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) skill. The writing pass uses [blader/humanizer](https://github.com/blader/humanizer) (MIT, vendored in `skills/humanizer/` with its licence). Fonts load from Google Fonts.

## License

[MIT](LICENSE). The photos in `docs/preview.jpg` are from NASA/JPL-Caltech and MSSS and are not covered by this licence; see NASA's media usage guidelines.
