# Personal Portfolio

Personal portfolio site at https://zackmiller.work, hosted on GitHub Pages. The page itself is one file, `index.html`, with no build step. Images, PDFs and the interactive map live in `files/`.

## Adding work each semester

1. Open `index.html` on GitHub and click the pencil icon to edit.
2. Find the block marked `PORTFOLIO CONTENT` near the bottom.
3. Copy any project inside `PROJECTS`, paste it below the others, and change the fields:
   - `id`: short, lowercase, hyphens only (this becomes a shareable link, like `/#my-project`)
   - `semester`: one of `fa26`, `sp27`, `su27`, `fa27`, `sp28`, `pre`
   - `status`: `progress`, `complete` or `planned`
   - `themes`: pick from the `THEMES` list (add a new theme there if you need one)
   - `summary`: one or two sentences for the card
   - `details`: bullet points for the pop-up
   - `links`: `[{ label: "Final report (PDF)", url: "files/report.pdf" }]`
4. Optional fields:
   - `result`: one sentence with the key finding. It shows as a highlighted "Key result" box.
   - `images`: `[{ src: "files/name.jpg", alt: "what the image shows", caption: "short caption" }]`. The first image is the card picture when the project is featured.
   - `featured: true`: puts the project in "Selected work" at the top of the Work section. Keep this to two projects.
   - `stat`: `{ value: "2,198", label: "what the number counts" }`. Shown on a featured card that has no image.
5. Add courses to that semester's `courses` list as `{ code: "ENV 520", name: "Resource and Environmental Economics I" }`.
6. Add the project's title and summary to the plain list inside the `<noscript>` block under `<div id="groups">`. Search engines and AI tools that skip JavaScript read this list. New roles in `EXPERIENCE` go in the `<noscript>` list under the timeline.
7. Update `LAST_UPDATED`, then click **Commit changes**. The live site updates in about a minute.

Semesters mark themselves as upcoming, current or past from their dates, so nothing needs changing when a new term starts. The "NOW" marker in the column moves through the current semester on its own.

Other settings at the top of the content block: `SEEKING` (the line under the headline about what you are looking for) and `HOME_BASE` (the city next to your email).

## Adding PDFs or images

Upload them into the `files/` folder (Add file > Upload files), then link to them as `files/name.pdf`. Save screenshots as JPG at about 1400 pixels wide to keep the page fast.

## Headshot

Upload a square photo, about 400 pixels wide, as `files/headshot.jpg`. It appears in a cut-corner frame in the About section. Until the file exists, nothing shows.

## Files

| File | What it is |
|---|---|
| `files/cm-magnet-stack.html` | Interactive CM Magnet Stack map, opened from the project pop-up |
| `files/cm-magnet-stack.jpg`, `files/cm-magnet-stack-overlay.jpg` | Map screenshots for the card and pop-up |
| `files/Miller-*.pdf` | Papers, reports and slide decks linked from project pop-ups. Teammates' email addresses were removed from the Hershey and Ross files. |
| `files/og-card.png` | Preview image shown when the link is shared on LinkedIn, Slack or iMessage |
| `files/Zack-Miller-Resume.pdf`, `files/Zack-Miller-CV.pdf` | Linked from the hero and Contact sections. Replace them with new versions under the same names. |

## Style rules

- No em dashes in the site copy.
- Keep it one page, no build step.
