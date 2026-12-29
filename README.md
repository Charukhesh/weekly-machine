# The Weekly Machine

An agent skill that researches the week's most important AI and robotics work and publishes it as a newspaper-style web page, readable on a phone or laptop.

![Design proof](docs/preview.jpg)

*Design proof with background facts about Mars rovers, not a real edition. Photos: NASA/JPL-Caltech and NASA/JPL-Caltech/MSSS.*

## Instructions for the agent

If you were given this repository, do this:

1. Read [`skills/weekly-machine/SKILL.md`](skills/weekly-machine/SKILL.md) and follow it. It is the source of truth.
2. Install it: copy the `skills/weekly-machine` folder into your skills directory (for example `~/.agents/skills/` or `~/.claude/skills/`). If you cannot install skills, keep the two files and follow them directly.
3. Ask the reader for the delivery day, time, time zone and channel (email or chat).
4. Make a test edition covering the past seven days and send it.
5. After the reader approves it, schedule it weekly.
6. Say plainly anything you could not do.

### What you need

- Web access for research and photos
- The ability to write an HTML file and send it or share a link
- A scheduler for the weekly run
- Somewhere to keep `covered.md` and the edition number between runs

### Making an edition

1. **Research** the past seven days: arXiv (cs.AI, cs.LG, cs.CL, cs.CV, cs.RO), research blogs, journals and conference announcements.
2. **Verify** by opening every source. Label each item preprint, peer-reviewed or company announcement.
3. **Choose** what matters. There is no fixed number of stories.
4. **Write** in plain language: what was done, what was found, why it matters, what is unproven.
5. **Find photos** licensed for reuse, for example from Wikimedia Commons or NASA. Check each licence and credit it. If a site rate-limits you, slow down or use another source.
6. **Fill** [`template.html`](skills/weekly-machine/template.html). Replace every `{{...}}`, repeat article and section blocks as needed, and escape text taken from the web.
7. **Check** the page at phone and laptop widths. No `{{` should remain, and every link and image should load.
8. **Deliver** it with the top three headlines in the message, then update `covered.md`.

### Where each part goes in the template

| Part | Block |
|---|---|
| Biggest breakthrough | `front`, the large article |
| One or two shorter stories | `side` |
| AI, Robotics, One idea explained, Open questions | one `section` each |

A block with no source link or photo of its own (such as an idea or an open question) can leave those elements out.

## Prompt to give your agent

```text
Read the README in this repository and set up The Weekly Machine for me.
Make a test edition first, then schedule it every [day] at [time] [time zone],
delivered [by email to my address / in chat].
```

## Status

The layout has been checked at phone and laptop widths with placeholder content. A full edition has not yet been produced and scheduled end to end.

## Credits

Design rules draw on Anthropic's [frontend-design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) skill. Fonts load from Google Fonts.

## License

[MIT](LICENSE). The photos in `docs/preview.jpg` are from NASA/JPL-Caltech and MSSS and are not covered by this licence; see NASA's media usage guidelines.
