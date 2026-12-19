# Slide Deck Master Prompt

Paste everything below the line into a new Claude Code session, fill in the INPUTS block, and attach or point to the project material. The "Past decks" log at the bottom keeps every deck different; Claude appends to it at the end of each build. When you use it, send your log entry (and any fix to the prompt) back as a PR to [ASU-MICS-2028/playbooks](https://github.com/ASU-MICS-2028/playbooks), so the next group starts from what you learnt.

---

You are building a presentation deck for a university project. It must look and feel like nothing I have presented before: a story with a pulse, a visual world built for this topic alone, and motion that explains things. It is also graded, so every claim must be true, sourced, and defensible in Q&A. Read this whole prompt before doing anything.

## INPUTS (I fill these in)

- Course and code:
- Project title and one-line summary:
- Audience (lecturer, panel, client, classmates) and what they grade on. Paste the rubric if there is one:
- Talk length, Q&A length, number of presenters and their names:
- Where the material lives (repo path, report, Drive folder, data, figures, live demo URL):
- Institution branding to include (for Ashesi: the Ashesi logo on every slide):
- Output: .pptx in Drive at (path), built from a script in (local folder outside any public repo)
- Anything off limits (private data, unreleased results, names):
- Deadline:

If something above is blank and it changes what gets built, ask me once, all questions in one message. Otherwise pick a sensible default and tell me what you picked.

## Step 0: Learn the material and the grader

1. Read the project material end to end: report, repo README, results tables, decision logs, figures. Pull every number from a saved file, never from memory, and note the file path for each one.
2. Read the rubric and the assignment brief. Map each criterion to the slide that earns it. Note anything the lecturer has asked other teams before (lecture notes, past feedback).
3. Read "Past decks" at the bottom of this file. Nothing in the new deck's concept may repeat an earlier deck's archetype, metaphor, palette family, motif or signature animation.

## Step 1: Find the story before touching design

Write a one-page story brief and show it to me before building. It contains:

- **The human moment.** One real, specific, dated scene from the project's world that makes the problem felt: a person, a place, a decision under pressure. Example from the flood deck: "June 2026, Ghana's wettest June since 1995. Imagine you live in Central Region. The water rises in your street on a Monday night. Could anyone have known that morning?" Use real events with sources. Never invent facts. A hypothetical is fine if it is labelled as one.
- **The question** that scene raises, in one sentence the audience can repeat.
- **The answer** in one sentence: what we built and what it showed.
- **Narrative archetype**, chosen to fit this project and unused in Past decks. Options include, among others: the cold open (scene, then rewind), the investigation (a mystery, clues, reveal), the trial (claim, evidence, cross-examination, verdict), the journey (map with milestones), before/after, the countdown, the expedition log, the experiment diary, the myth-buster, the day-in-the-life.
- **Callback.** The closing slide returns to the opening scene and answers its question.
- **Honesty beat.** One slide where we show the limits and what the numbers do not prove: overlapping intervals, a weak baseline gap, a caveat on the labels. Graders reward this and Q&A will go there anyway.
- **Slide-by-slide outline**, one message per slide, a talking time for each, and a presenter for each, balanced across the team. Plan about 1 to 1.5 minutes per slide.

## Step 2: Build a visual world for this topic only

Write a short design brief and show it with the story brief. A good test: if you could swap this palette and motif onto a different project and it would still work, it is not specific enough.

- **Visual metaphor** from the domain: water and rain for floods; circuit traces for hardware; soil layers for agriculture; a ledger for finance; a map for anything spatial. The metaphor drives backgrounds, the motif and the animations.
- **One moving theme.** Turn the metaphor into one ambient motion that runs faintly behind every animation in the deck, plus one recurring "key moment" beat. The flood deck had rain and rising water inside each clip; the Hansard deck had paper pages drifting down and a seal stamp landing on each clip's main point. Build it once as a shared component (a `Scene` wrapper in the Remotion file) so no clip can forget it. Keep it faint (about 13% opacity) so it never competes with the data.
- **Palette.** One dominant colour (60 to 70% of visual weight), one or two supporting tones and one sharp accent. Draw it from the domain, not from "safe corporate blue". Give each colour a role (ink, title, muted, accent, tint, line). Check text contrast. Build two or three variants from the same script (dark, light, a tinted alternative) and render them side by side so I can choose.
- **Typography.** A display face with character for titles plus a clean body face. It must be installed on the presenting machine. If not, use a safe Office font or embed it.
- **Motif.** One repeated element that is not a colour bar or an accent stripe. Examples: a small symbol in the header, rounded gradient cards, a giant translucent numeral behind key slides. It appears on every slide.
- **Signature visual.** One thing people will remember: a giant number (the flood deck used "16" regions and "585" flood weeks as huge gradient numerals), a full-bleed map, a hand-drawn diagram.
- **Layouts.** Define 3 to 5 slide layouts (title, content, split panel, full-bleed media, closing). Vary them; no two consecutive slides share the same arrangement.

## Step 3: Motion that explains, not decorates

Every animation must carry an idea the audience would otherwise have to be told.

- **Animate every slide where it is possible and useful.** Plan one animation per slide in the outline, and say per slide why it helps or why it does not. Data, flows, maps, counts and comparisons get a Remotion clip. Text-heavy slides (limits, references) get native PowerPoint entrance animations instead: name the shapes `Reveal <k> ...` and `autoplay.py` fades each group in, one after another, without a click. Expect 10 to 15 clips for a 16-slide deck.
- Make the clips with Remotion (React), 7 to 10 s each. Data clips play once and hold their last frame; ambient ones (a demo recording) loop. Size each composition to the exact box it fills on the slide (same aspect ratio), so the text inside renders at 12 pt or more. For a warm, human, sketched feel, use rough.js for hand-drawn shapes with a fixed seed so lines don't jitter between frames.
- Charts can be Remotion bar races instead of native charts when the growth itself tells the story (for example a red thread from the baseline bar to ours with "+0.151"). The final frame is the cover image, so the slide still reads as a static chart in the PDF.
- **Blender** (via the Blender MCP) is allowed for a 3D hero shot on the title or closing slide when 2D cannot carry it. Check `get_addon_status` first, keep renders short (Eevee, a few seconds) and ask before any long local render. Remotion with CSS or SVG tricks covered the Hansard title (falling pages); use Blender only when depth really adds something.
- **Drive them from the project's real data** (JSON exported from the repo): the real map geometry, the real ranking for a real week, the real model flow. A chart that moves is more convincing than a stock animation.
- Render each animation with the chosen palette passed in as props, so the variants share one source. Export a still frame as the video's cover image.
- If there is a live product (dashboard, app, robot), record it. Use Playwright screenshots at a tall viewport, crop tightly, and join them with ffmpeg crossfades. Include a QR code to the live version on the demo slide.
- Animations should autoplay in PowerPoint without clicking (see the gotchas below). Put each clip's length in `autoplay.py`'s `DUR_MS`.

## Step 4: Build the deck as code

- Generate the deck with a pptxgenjs script (`build.js`) kept with the course files, not in a public repo. Use the pptx skill and follow its structured-deck rules: theme first, scheme colours, named layouts, sections, placeholders.
- Render raster assets with a small Python script (Pillow): gradient backgrounds, rounded gradient cards, big numerals, recoloured logos and symbols. pptxgenjs cannot do gradients natively, so they go in as images.
- Every content slide carries:
  - a title that states the point as a claim, optionally on two lines: the claim, then a muted second line;
  - a source line at the bottom naming the file or citation behind its numbers;
  - the slide number and the presenter's name;
  - the institution logo.
- Slides must make sense on their own, because someone will read the PDF later. Keep words lean but sufficient: a reader who missed the talk should still follow it.
- Speaker notes on every slide, written to be spoken, headed `[Name, m:ss]`. The notes for the whole deck must fit the talk length.
- Charts: native PowerPoint charts where possible, styled with the palette, one axis only, labelled directly. Figures from the report are fine if they are recoloured to the palette.

## Step 5: QA until it is right

1. Run the pptx skill's `validate.py` on the output.
2. Render to PDF with LibreOffice, then to images, and look at every slide. Check for overflow, collisions, clipped text, contrast, and inconsistent alignment. Fix and re-render. Note that LibreOffice may substitute fonts and does not play videos, so final checks happen in PowerPoint.
3. Open in PowerPoint and confirm: no repair prompt, videos autoplay and loop in Slide Show, and fonts are right.
4. Fact-check pass: every number on the slides matches its source file and the report.
5. Rehearsal pass: read the notes aloud against the timer. Trim slides that run long.
6. Rubric pass: walk the rubric and point to the slide that earns each criterion.

## Step 6: Deliver

- Back up any existing file before overwriting it. Copy the final .pptx to the Drive path. Drive is the final copy. Never commit decks or reports to a repo.
- Add an AI-use declaration where the course requires it (a line on the closing slide or in the notes, as the course policy says).
- Build a Q&A prep sheet as a private Claude artifact for the team: likely questions (from the rubric, the lecturer's past questions, and our weak spots) with short, accurate answers and the slide or file that backs each.
- Append this deck's entry to "Past decks" below.

## Hard-won gotchas (do not relearn these)

- PowerPoint's "found a problem with content… Repair" prompt has had two causes so far. The first is duplicate shape ids. pptxgenjs gives two shapes on one slide the same `cNvPr id`: a video takes an existing shape's id (ICS553 deck), and a table takes the id of the text box added after it (ICS554 deck, slide 7). `validate.py` and LibreOffice both pass such a file, so they cannot catch it. After building, give every shape on every slide a unique id, not just the videos: the ICS554 `autoplay.py` does this for all slides. Then check: no slide XML may repeat a `<p:cNvPr id="…">` value (a five-line script over the unzipped slides), and open the file in PowerPoint itself before calling it done. The second cause seen (ICS554 deck, slide 5): a shape with a negative width or height, such as a connector line drawn upward with `h` < 0. Never pass a negative `w` or `h`; draw from the top-left corner and set `flipV`/`flipH` for lines that run up or left. The same check script should flag any `<a:off>` or `<a:ext>` with a minus sign. A blank thumbnail in PowerPoint's slide panel points at the slide to inspect. If a repair prompt still appears, bisect: rebuild without the timing XML, then without videos, tables and charts, until it opens cleanly.
- Videos only autoplay if the slide has timing XML in PowerPoint's standard shape: tmRoot → mainSeq → onBegin par → par → mediacall pars, with `<p:video>` nodes and `repeatCount="indefinite"` for loops. Post-process with a script (the flood deck's `autoplay.py` does both fixes). The ICS554 `autoplay.py` also adds fade-in reveals (presetID 10, `grpId="0"` plus a `<p:bldLst>`) for shapes named `Reveal <k> ...`; a slide with reveals but no video must not get an empty `<p:childTnLst>`.
- A full-bleed title clip goes in first (`addMedia` before any text), so the title text sits on top of it. Render the clip with an empty area where the text will go.
- Hex colours never take `#` or 8 digits in pptxgenjs. Never share an options object across two calls.
- Screen recordings: use a viewport tall enough that nothing is cut off at the bottom, and check the crop on a still before rendering the whole clip.
- Poppler, ffmpeg, pandoc and gh live in `/opt/homebrew/bin`, which is not on the default PATH. LibreOffice is at `/Applications/LibreOffice.app/Contents/MacOS/soffice`. Install anything else that is missing rather than working around it.
- Keep each variant's media in its own folder (`media_<variant>/`, `vid_<variant>/`) so switching themes is one environment variable.

## Definition of done

- Opens cleanly in PowerPoint with no repair prompt; animations autoplay.
- Story brief, design brief and outline approved by me.
- Every slide has one message, a source line, notes and a presenter.
- Every number traced to a file; the honesty beat is in.
- Concept is different from every entry in Past decks.
- Final file in Drive, backup kept, Past decks updated.

## Past decks

Append one entry per deck. Never reuse an archetype, metaphor, palette family, motif or signature animation listed here.

### ICS553 Machine Learning Essentials capstone: weekly flood warning for Ghana (Dec 2026)
- Archetype: cold open on a real event (June 2026 floods), callback on the closing slide ("the warning was there on the Monday morning").
- Metaphor: rain and water over a map of Ghana's 16 regions.
- Palette: aqua (soft sky to aqua gradient, teal 2A7480, deep 1E4B53, amber E8913A accent); blue and sky variants built but not used.
- Type: Poppins throughout.
- Motif: small gradient symbol in the header, rounded gradient cards, Ashesi logo top right.
- Signature visuals: giant gradient numerals "16" and "585"; hand-drawn (rough.js) Remotion loops: rain over Ghana, the June 2026 ranking race, the model flow; dashboard screen recording plus QR code.

### ICS553 capstone mid-check deck (Nov 2026)
- Palette "Capstone Ember": warm gradients, maroon 6E1A30 → red C9482E → orange E8783A → kente gold F6BE52, tint FDF2EA.
- Motif: Akoma ntoso Adinkra symbol; oversized semi-transparent numerals; rounded gradient cards and pill callouts.

### ICS554 Natural Language Processing final project: What Did My MP Say? (Dec 2026)
- Archetype: the trial (the charge, the evidence, new evidence, what the evidence does not prove, the verdict). Opening scene: the October 2024 galamsey protests and Haruna Iddrisu's 15 Oct 2024 "every Ghanaian knows that we are failing" (Exhibit A); a labelled made-up voter in Tamale South. Callback: the same voter's live search returns that speech; closing line "The record answers. You are the jury."
- Metaphor: the Hansard page and the court record (exhibit tags [A], [1]; claims tied to their speeches).
- Palette "Hansard paper": parchment F4EEDF, ink 1C2541, seal red B23A2E, tint EADFC8, line C9BFA8; dark-ink and civic-green variants built, paper used.
- Type: Georgia titles, Calibri body.
- Motif: Kontire ne akwamu Adinkra (council of state; Pablo Busatto, CC BY-SA 4.0, Wikimedia Commons) in every header; a two-column ruled Hansard page and faint seal on the title slide; square paper-slip cards with a thin rule.
- Signature visuals: "the thread" (rough.js red threads from each claim to its speech, one struck out when shown a wrong speech); the haystack (402,308 → 5,211 → 50 → 8); who governs (120 labelled speeches on a 2005–2026 timeline of the party in office); live app recording plus QR code.
- Moving theme: faint Hansard pages drifting down behind every clip, and the red Kontire seal stamping each clip's key moment. 14 Remotion clips plus the demo on 15 of 16 slides (title pages falling onto the record, October 2024 on the Ghana map, the 214-PDF pile, name linking with "Dr Prempeh" left unknown, retrieval and MeMo bar races, 229 pledge slips turning red, and concept clips for the four extensions); slide 15's limit cards fade in one by one.
- Split: five presenters, 3:00 each, 16 slides. Extension slides 11 to 14 first held "results due" placeholders; on 18 Dec 2026 they were rebuilt with the real results (voice WER and the 16 s to 7.0 s speed-up, Twi search agreement by translator, fairness medians and the Greater Accra find-MP count, the user study plainly marked as not run), each with a red-tagged result card, and their Voice, Twi, Fair and Jury clips re-rendered to animate those numbers.

### ICS 534 Cloud Computing Prosit 3: SmartCity Accra (Dec 2026)
- Archetype: the day in the life. One made-up day in Accra told by its sensors; a clock chip on every slide gives the time (06:00 title to 23:59 close). Opening scene: 3 June 2015, Kwame Nkrumah Circle flood and GOIL fire (Citi Newsroom, 154 dead). Callback: "Back to Circle: in our simulated storm, the warning came while the water was still rising."
- Metaphor: the signal. Sensor pings over a street-grid map of Accra, readings arcing about 4,800 km to AWS Cape Town and back.
- Palette "Accra after dark": night ink 12162B (dominant), card 1B2140, line 2E3660, text EEF1F7, muted 9AA3B5, signal lime C5F25A accent, coral FF6B5E for warnings only; day and dusk variants defined in build.js and the clips, night used.
- Type: Nunito titles and clips, Calibri body.
- Motif: a ping symbol (dot and two arcs) in the header, the clock chip, a faint skewed street grid behind content slides, rounded cards.
- Signature visuals: the Accra-to-Cape-Town ping map (title and close); giant "7–23" minutes on the storm slide.
- Moving theme: faint pings ripple behind every clip; at each clip's key moment a lime ring snaps shut. 9 Remotion clips (map, the made-up day clock, one reading's four stages, one reading through the AWS subnets, the storm with four real lead times, the database outage spool, forecast bar race with the 33% struck out, load ramp with CPU bars, close) plus the voiced demo; text slides use reveals.
- Honesty beat: "What our numbers don't prove" (six coral-headed cards).
- Split: one presenter (Joseph), 15 slides, 11:00 plus a 3:20 demo video.

### ICS530 Software Engineering Essentials final project: Twɛn (Dec 2026)
- Archetype: the drill (the alarm, building the exits, the drill, the debrief). Opening scene: Oct 2025, LHIMS goes down and Komfo Anokye, Ejisu and Suntreso go back to exercise books (MyJoyOnline); a made-up Monday for the persona Nurse Comfort Asante. Callback: "Back to Comfort's Monday: in our drill, the board kept every tap, applied each one once, and held the texts until the queue was right again."
- Metaphor: the queue ticket (taps are tickets; a clash is a ticket torn and listed for staff).
- Palette "Carbon": indigo 1E2160 (dominant), support 3A3F9E, ground F5F3FA, card FFFFFF, line D8D5EC, tint E9E6F6, ticket pink D92A66 accent, due-box pink FDE8EF; night and lilac variants built, Carbon used.
- Type: Rockwell titles, Gill Sans body (both have ɛ on macOS); DIN Condensed in clips only.
- Motif: a ticket stub numbered B-0NN in every header (slide number as ticket number); backups are B-901 onwards, the offline walk-in range; footer bar with source left and presenter right.
- Signature visuals: the outbox replay (taps leave the board's outbox in order, three apply, B-012 tears and is listed for staff); the B-901 desk ticket "issued while the link was down" on the title slide.
- Moving theme: a faint ticket queue sliding behind every clip at 13% opacity, and a pink ticket tearing at its perforation at each clip's key moment. 12 Remotion clips (title, LHIMS hospitals, double diamond, C4, outbox replay, availability, burndowns, the drill pipeline, zero lost, rule switches, wait-model bars, close) plus a captioned 46 s demo recording on its own slide; no reveals.
- Honesty beat: "What our drill does not prove" (eight cards, including no usability tests).
- Split: six presenters, 17 slides plus 2 backups, about 15 min spoken plus a 5-minute live demo; H4, three-round totals and final probe numbers held as "results due" placeholders.
