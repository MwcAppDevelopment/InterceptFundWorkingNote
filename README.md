# Surviving Contact With the Real World — How This Was Made

This repository contains an interactive artifact, **`Surviving-Contact-With-the-Real-World.html`**, that I built as a response to *Intercept* — the $500M philanthropic initiative to end respiratory infections announced June 24, 2026. This README exists for one reason: **transparency about how I made it.**

I used an AI tool to build it, and I want to be completely open about that — including the full conversation transcript and every revision below. I'd rather show my work than hide the seams.

---

## How I work with AI

I'm a generalist. My edge isn't deep specialization in immunology, aerosol science, or epidemiology — it's the ability to look at a complex problem, find the load-bearing assumption everyone is glossing over, and design an approach around it. AI tools let me **translate that generalist instinct into something rigorous and concrete** faster than I could alone.

In this project the division of labor was deliberate:

- **I brought** the core thesis, the judgment, and the direction — the argument that any intervention has to survive contact with the real world; the offense-vs-defense framing; the far-UVC conspiracy scenario; the insistence that source control is three distinct behavioral pillars; the call to treat the fragility map as a hypothesis to be measured rather than a fact; and every editorial decision about tone and emphasis.
- **The AI brought** speed and craft — synthesizing the source material, pressure-testing my logic, turning my framing into a working interactive model built on *Intercept's own published math*, writing and debugging the code, and verifying the numbers.

The result is meant to demonstrate not just *what* I think about this problem, but *how* I approach hard, ambiguous problems in general: start from the source, stress-test it, find the real constraint, and build something that makes the argument tangible.

**Tool used:** Claude (Anthropic), in an agentic mode that can read files, run code to verify calculations, and build interactive artifacts. AI responses in the transcript below are summarized for length; **my prompts are reproduced verbatim** so you can see exactly what I asked for and how my thinking evolved.

---

## The approach, in brief

1. **Start from the primary source.** Read the Intercept essay closely and confirm understanding before reacting.
2. **Think out loud, then stress-test.** I shared an unfiltered stream of consciousness; the AI engaged as a thinking partner, agreeing where warranted and pushing back where my logic was loose.
3. **Find the load-bearing assumption.** The essay's elimination math depends on two *behavioral* inputs (uptake) that it treats as fixed. That became the spine of the whole piece.
4. **Make the argument tangible.** Rather than write another essay, build an interactive model — using Intercept's own formula — so a reader can *feel* how fragile a tech-only strategy is.
5. **Iterate relentlessly.** Eight rounds of revision on the model, the visuals, the interaction design, and the prose — each driven by a specific point I wanted to land.
6. **Verify.** Every formula was checked against the source's published parameters; the code was syntax-checked and its logic simulated before each hand-off.

---

## Full conversation transcript

> My prompts are verbatim. AI turns are faithful summaries, marked as such.

### Turn 1 — Understand the source
**Me:** *"Ok - so take a read through this substack post about ending respiratory infections. Then give me a brief summary to ensure you understand it all"*

**AI (summary):** Located the Intercept Substack post (saved as a PDF in the folder), extracted its full text, and summarized it: a $500M initiative betting on two technologies — broad-spectrum preventatives (BSPs) and air cleaning technologies (ACTs) — to radically reduce and eventually eliminate respiratory infections, plus the underlying disease burden, the funding gap, and the elimination math.

### Turn 2 — My unfiltered take
**Me (verbatim):**
> Well, I'd love to get funding to work on something like this... *(I shared nine numbered thoughts: that the initiative is worthwhile but hard; that the post focuses on technical/medical solutions while the behavioral dimension is enormous; that attitudes toward vaccines, pharmaceuticals, and UV light are fraught in the current environment; that many people don't treat respiratory viruses as serious and go to work/school sick; that other cultures behave differently (e.g., masking when sick in parts of Asia); that the interventions emphasize "defense" while under-investing in "offense" — simply staying home when sick; and that the right framing is to spend effort where actors are most receptive, and to move them toward receptiveness over time where they aren't.)*

**AI (summary):** Engaged point by point. Agreed my strongest move was that the project *relocates* the behavioral/political problem rather than escaping it. Noted that Intercept's own elimination footnote depends on ~62% BSP uptake and ~50% ACT uptake — behavioral numbers in technical costume — and that at R₀=3 their baseline sits exactly at the elimination threshold, so any erosion of trust pushes it back above 1. Pushed back where useful (e.g., that convenience in product design *is* itself a receptiveness strategy). Offered to turn the thinking into a deliverable.

### Turn 3 — Commission the artifact
**Me (verbatim):**
> ...it would be really cool to build out an artifact that helps put this line of thinking into stark relief - that whatever interventions/ideas/technology that is developed, actually has to interact with the real world. As an example... even though far-UVC is invisible infrastructure that is seemingly safe, you are one influencer away from a "NO FAR-UVC" movement... So to me, building a durable, anti-fragile approach to this is important, and leading with tech might make the general public shy away from the idea all together.

**AI (summary):** Asked two clarifying questions (what form, and who the audience is). I chose **both** an interactive model *and* a fragility map, and explained the audience is people in AI, think tanks, and philanthropy — a work sample showing how I think. The AI then built v1 of the artifact: a live R_e calculator using Intercept's own formula (with an added source-control lever), "real-world shock" buttons, a fragility map of interventions by technical readiness vs. social/political durability, and a closing section articulating my approach. Math was verified against the source (R₀ × 0.334 at baseline) and the code syntax-checked.

### Turn 4 — Sharpen the model and the map
**Me (verbatim):**
> ...I want to break down the source control into the specific pillars rather than having one category. So think of something like "stay home when sick" attitudinal penetration, "paid sick leave" adoption, "mask when symptomatic" behavioral adoption... The fragility map is simply an assumption, so should be labeled as such. In reality, the Intercept project should fund studies/surveys that try to truly understand the social/political durability and technical readiness of each of these potential interventions... and there should be projects that aim to move them to more favorable coordinates. Think of market-shaping activities like disease state awareness campaigns.

**AI (summary):** Split source control into three independently-modeled pillars (with their own efficacies, combined multiplicatively) and a combined-reduction readout; updated the shock buttons accordingly. Re-labeled the fragility map as an explicit assumption with a warning banner, reframed it as a *measurement-and-movement program*, and added dashed "market-shaping" arrows showing where funded work could move each fragile intervention. Re-verified the math.

### Turn 5 — Tie market-shaping to interaction
**Me (verbatim):**
> ...I want to make sure the dotted arrows for market shaping to show up when you actually click the scenario buttons. It should also be explained in the details of the web page that you should click to show the market shaping activities and the arrows showing the movement of those activities.

**AI (summary):** Made the arrows click-driven: clicking any intervention reveals its specific "market-shaping play" in the side panel and draws the arrow to where the work could move it; already-durable tools show a "protect it" note instead. Added the click instruction to the banner, legend, and default panel text.

### Turn 6 — Make on/off state legible
**Me (verbatim):**
> Update the model to show that a scenario has been toggled on and off so the user can understand what is selected. Right now, it's hard to keep track of because the visual interface doesn't clearly show an ON/OFF state for the real-world events

**AI (summary):** Added a clear ON/OFF pill and active-state highlight to each event button, with the active event named in the panel; hand-tuning a slider clears the active state and marks the inputs "Custom."

### Turn 7 — Allow experimentation by stacking
**Me (verbatim):**
> ...it doesn't allow for more than one scenario to be on a time. I want to make sure the user can experiment... to turn on multiple scenarios at once and examine the effect. Obviously, this is different for the Full portfolio, hardened example, which would turn off the Paid Sick Leave, Stay home when sick, Mask-when-symptomatic buttons, but in that scenario they would all be restored to their activated levels

**AI (summary):** Reworked the toggle logic so independent events stack and their effects combine, while events that control the same slider remain mutually exclusive — so "Full portfolio, hardened" switches the individual levers off but holds them at its built-in levels. The combined state was simulated and verified.

### Turn 8 — Tighten language and calibrate a claim
**Me (verbatim):**
> Change any references to "electorate" to population. Change the "stay-home-when-sick" norm to be less socially/politically durable. I don't necessarily think we can classify our stay home when sick attitude as cultural prevalent... Also, the prose is a bit too declarative that behavior is being ignored - I know the people working on the project understand that behavior is part of the success. The thing I want to pull through is that you have to design this approach with behavior as a vital input/characteristic, not an afterthought, and that truly addressing this problem will require different behaviors (in populations, governments, healthcare settings, schools, etc.) to ensure the solution is anti-fragile

**AI (summary):** Replaced "electorate" with "population"; moved the stay-home-when-sick norm into contested territory on the map (noting the norm has to be *built*, not assumed, with its own market-shaping arrow); and softened the framing throughout so it argues for behavior as a core design input from day one — and for the different behaviors needed across populations, governments, healthcare settings, and schools — rather than implying the team ignored behavior.

### Turn 9 — This README
**Me (verbatim):**
> Can you create a markdown document that I can upload as a readme to give transparency to the people I'll be sharing this with about how I approached this conversation... I use AI tools to augment my natural intellect and problem solving skills and translate a generalist mindset into a skillful, meaningful approach... The readme should include a transcript of this conversations and the revisions we made throughout. Again - the goal here is maximum transparency.

**AI (summary):** Produced this document.

---

## A note on rigor and honesty

The interactive model is **illustrative and deliberately simplified.** It is built on Intercept's own published parameters (footnotes 19/35 of the essay):

> R_e = R₀ × (1 − BSP efficacy × BSP uptake) × (1 − ACT efficacy × ACT uptake)

extended with three independent source-control pillars combined multiplicatively (stay-home-when-sick ≤30%, paid sick leave ≤18%, mask-when-symptomatic ≤20% at full adoption). Treating the pillars as fully independent slightly overstates their combined effect, since paid leave works partly *through* staying home — this is flagged in the artifact itself. The pillar efficacies, the fragility-map coordinates, and the shock magnitudes are **explicitly labeled as assumptions** for building intuition, not measurements or forecasts. The whole point of the fragility map is that those coordinates *should be measured*, not assumed.

Every calculation in the artifact was checked against the source's published math, and the interaction logic was simulated before completion.

---

## Files

- **`index.html`** — the interactive artifact
- **`README.md`** — this document.
- `Ending respiratory infections_Substack Post.pdf` — the source material I was responding to.

*— Mike Cottone · mcottone13@gmail.com*
