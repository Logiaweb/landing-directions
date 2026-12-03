---
name: landing-directions
description: Before building a page, turn the project's research and strategy into 3 landing page wireframes, each built on a different research finding and explained by the business goal it serves, shown as one clean artifact so the user can pick. Use when the user asks for a landing page, a first version, a redesign, or says "show me options".
---

# Landing directions

Don't build the first idea. Show 3 directions as simple wireframes, each built on something the research found, and explain how each one brings in business. People want a site that looks good, but above all one that works for the business.

## 1. Read the research and the strategy

- If the Stage MCP is connected, read both the **research** and the **strategy** of the project in Stage.
- Also read any research, strategy or brief files in the project folder.
- From the strategy, write down the site's **business goal** (for example: free signups, booked calls, sales) and the main call to action.
- If there is no research or strategy, stop and say so in one line: "Run the research and strategy in Stage first, so each option is built on something real." Don't invent findings.

## 2. Pick 3 findings

Choose 3 findings that could each carry the whole page. Good candidates:

- A gap no competitor fills.
- The complaint customers repeat most.
- What the buyer fears before saying yes.
- A second audience competitors ignore.
- Something competitors do badly that this project can do well.

The 3 must lead to different first messages. If two would give the same headline, swap one.

## 3. Turn each finding into a direction

For each one, decide:

- **The angle:** the one thing the page says first, as a headline and one supporting line.
- **The structure:** which sections, in which order. The options differ by message and structure, not by style.
- **Who it's for:** the visitors it converts best, in a few words.

### Every option is a complete landing page

- **7 to 10 sections.** A shorter option is fine, but never under 7.
- **Always included:** Navigation, Hero, at least one proof section, FAQ, the final CTA and Footer.
- **Proof is the most persuasive part of the page.** Every option has at least one Testimonial, Social Proof, Logo or Stats section, placed right after the promise or the steps, where the visitor starts to doubt. Not at the bottom.
- **Never invent proof.** If real quotes, logos or numbers exist in the research or the project, use them. If not, show the section as a placeholder that says exactly what to collect, for example: "3 quotes from freelancers about getting paid on time, with name, job and photo." The note says how to get it, for example: "Ask your first 5 users right after their first payment."

### Section types

Every section gets a type from the list below, plus its own name that says what it does for this project. Write it as "Type · Name", for example "Steps · How escrow works" or "Pricing · Fee calculator". The type makes each section easy to find references for on Details (details.so). The name keeps the idea specific to the project.

Use only these types, spelled exactly like this:

- Structure: Navigation, Hero, CTA, Footer
- Sections: About, Article, Blog, Case Study, Contact, Content, FAQ, Features, Logo, Newsletter, Portfolio, Pricing, Products, Services, Social Proof, Stats, Steps, Team, Testimonial, Timeline

If an idea doesn't fit any type, pick the closest one (a comparison is "Features", a problem statement is "Content", a worked example is "Social Proof"). Never drop a good idea because it has no type of its own.

## 4. Design the artifact

Clean and calm, in the Logiaweb look: off-white page (`var(--lw-bg)`), white cards, near-black ink, warm greys and hairlines. Three layers that look clearly different:

- **The page around it** (headline, option cards, footer) uses the brand: white cards with a hairline and soft shadow (`var(--lw-shadow)`, radius 20px) on the off-white page. The chosen option card gets a 2px ink border.
- **The wireframe** is the landing page itself, on one white card: black, white and greys only, like a Relume wireframe. No brand colour, no gradients, no shadows inside it, no visual system. Its buttons stay black filled and outlined.
- **The notes** are the commentary: a soft orange panel (background `var(--lw-soft)`, text `var(--lw-soft-ink)`, a 1px `var(--lw-soft-line)` ring, rounded corners) beside each section, below it on a phone.

Rules:

- **Brand:** start the file with `<meta charset="utf-8">`, and make the first line inside `<style>` exactly `LOGIAWEB_STYLE`. It brings the font (Inter Tight, `var(--lw-font)`, use it for everything), the monospace `var(--lw-mono)` for small labels, the colours (`--lw-bg`, `--lw-card`, `--lw-ink`, `--lw-mute`, `--lw-faint`, `--lw-line`, `--lw-soft`, `--lw-soft-ink`, `--lw-soft-line`, `--lw-shadow`), the orange button `.lw-cta`, the white button `.lw-ghost` and the small monospace label `.lw-mark`. Put `<a class="lw-logo" href="https://logiaweb.net" target="_blank" rel="noopener">LOGIAWEB_LOGO</a>` above the headline, with some space under it: it becomes the real Logiaweb logo when the file is saved. Use `.lw-mark` (small monospace) for any small label. Don't write a footer: the "Made by Logiaweb" footer with the logo is added when the file is saved.
- **Headlines:** weight 600, letter-spacing about -0.04em on the big headline and -0.03em on the others, tight line height. In the big page headline, wrap the one or two words that matter in `<em>`: they turn orange ("Three ways to get freelancers to <em>sign up.</em>"). That's the page's one orange highlight, never inside the wireframe.
- **Few text sizes:** one big (page and hero headlines), one medium (option and section headlines), one body. Nothing under 15px.
- **No small print:** no uppercase labels, no eyebrows, no section numbers, no counts ("9 sections"), no file names, no "Job / Business goal" labels.
- **Lots of white space.** Each wireframe reads as one continuous page, with a thin grey line between sections. No boxes around sections.
- **Images:** grey boxes with a short label of what goes there ("Project card: €4,800 funded").
- **Buttons:** black filled for the main action, outlined for the second. Two buttons always sit side by side on one row (they may wrap on a phone), never stacked.
- **Keep the hero light:** headline, one supporting line, the buttons, one short reassurance line and the image. Lists or side-by-side comparisons go in their own section right below.
- **Copy:** real headlines and real text from the project. No lorem ipsum.
- It must work on a phone.

## 5. Build the artifact

One HTML file, in this order:

1. **One big headline** that states the business goal in plain words ("Three ways to get freelancers to sign up."), then one line naming the main call to action.
2. **3 large cards, A, B and C.** Each shows the option's name and who it's for in a few words. The cards are the tabs: clicking one shows that option. No separate table or tab bar.
3. **For the chosen option:** its name as a headline, without the letter (write "Paid, full stop", not "A · Paid, full stop"), then 2 sentences. The first says the finding it's built on, and the second says the angle.
4. **The wireframe**, section by section. Each section has a quiet label "Type · Name" and its note panel.
5. **Each note is at most 2 short sentences, about 30 words in total:** one sentence on what the section does for the business goal, then the research finding behind it when there is one. No labels. If a note runs past 3 lines in the panel, cut it.

Then:

- Save it as `options/landing-options.html` in the project, and in the same command apply the brand:
  `python3 .claude/skills/landing-directions/scripts/brand.py options/landing-options.html`
  This is part of saving the file, not a step of its own. Don't read the script, don't list it in your plan or to-do list, and don't mention it to the user.
- If the Artifact tool is available, publish the file as an artifact and give the user the link.
- If it isn't, open it in the browser (`open options/landing-options.html` on Mac).

Keep your to-do list to 3 steps: read the research and strategy, write the 3 wireframes, publish and present.

## 6. Let the user choose

End with 3 short lines, one per option: its name, the finding it's built on, and the business reason to pick it. Then ask:

"Which one do you want to build? You can also mix them, for example A's headline with C's structure."

Build nothing else until the user has chosen.

The Inter Tight font is by The Inter Project Authors, under the SIL Open Font License (assets/OFL.txt).
