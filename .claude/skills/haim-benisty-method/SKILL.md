---
name: haim-benisty-method
description: The full "edit video with Claude" method from Haim Benisty's guide (עריכת וידאו בקלוד - המדריך המלא, YouTube @haim.benisty). Use before planning ANY video, to choose the video type, build the brief (type, message, goal, audience, magic phrases, voice/music), show a script for approval before rendering, and save lessons back into the skills. Triggers: עריכה נכונה, שיטת עריכה, איך עורכים, איך לערוך נכון, מילות קסם, ביטויי קסם, תסריט לאישור, edit properly, editing method, magic words, video brief.
---

# Haim Benisty's method: editing video with Claude

Source: "עריכת וידאו בקלוד - המדריך המלא" by Haim Benisty (YouTube, https://youtu.be/E6fTSxKvwWw, 17:35).
Learned from the full Hebrew auto-transcript. The visual parts of the video (the example clips themselves) were not watched, so anything here about how a result looks comes from what he says, not from his screen.

His core idea: Claude Code can edit at studio level when it gets (1) an organised project folder with the brand assets, (2) a clear brief built in a fixed order, (3) a few "magic phrases" that steer the style, and (4) a script-approval step before any long render. Then every good or bad result is written back into a skill, so the editor learns the person's taste over time.

This skill is the planning layer. The actual building is done with `ilay-video-editor` (B-roll reels, studio), `video-codes` (recipes for each look) and the studio skills (`talking-head`, `faceless-reel`).

## 1. Setup (what he uses)

- Claude desktop app, working in **Claude Code** (not regular chat), on a strong model (he says "5.5 and up").
- One folder per project: `Claude/פרויקטים/עריכת וידאו`. Open a new Claude Code chat inside that folder, so Claude takes everything it needs from it.
- Put the brand kit in the folder: logo, brand colours, design language, photos to use, music saved over time. "Everything about video editing stays organised in this folder."
  - In this repo the equivalent is: `look-ilay-meat.md` + `fonts/` in `ilay-video-editor`, the root images, and `edits/<name>/` per video.
- Optional paid add-ons (ask Bar before using, they cost money): **Magnific** or **Higgsfield**, connected to Claude, to generate cinematic AI video clips and professional voice-over that Claude inserts into the edit. He says this is what gives videos "depth" instead of only typography and flat elements.
- Optional: realistic 3D device models (phones, tablets, laptops with reflections and lighting) for app/site mockups. He offers his kit on his Skool site; put it in the project folder. Do not download or use it without Bar's approval.

## 2. The five video types

Always decide the type first. Each type has a route in this repo.

| Type (his name) | What it is | Route here |
| --- | --- | --- |
| מושן גרפיקס (motion graphics) | Text, shapes and animations written in code, frame by frame. No editing software. | HyperFrames in the studio + `video-codes` #5 |
| וידאו ממצלמה (on-camera video) | The person films themself; Claude cuts it and dresses it with elements and effects that illustrate what is said. | `talking-head` in the studio |
| קולנועי (cinematic) | An ad-style video built from a script, with AI-generated cinematic clips, voice-over and music. | needs Magnific/Higgsfield (paid, ask first); otherwise real footage + `video-codes` #1 |
| מוקאפ (mockup) | A site or app shown inside realistic devices. | HyperFrames + device frames; Playwright screen captures of the site |
| אווטאר / דמויות (avatar / characters) | Talking characters, realistic or animated, from an idea and a script. | needs an AI video tool (paid, ask first) |

For ILAY MEAT the usual types are on-camera (Ilay talking) and event B-roll reels; motion-graphics touches go on top.

## 3. The prompt structure (the brief), in this exact order

1. **Video type.** "צור לי סרטון מושן גרפיקס" / "צור סרטון קולנועי" / "צור סרטון של וידאו עם מצלמה".
2. **Message, goal and audience.** What the video says, what it is for, who watches it.
   His example, word for word: "צור סרטון שמציג את בנייה של העיר ירושלים מאז ועד היום. המטרה של הסרטון היא לשמש כסרטון רקע באירוע של עיריית ירושלים והוא מיועד לקהל של אנשים שבאים ככה לצפות ורוצים להתרשם מהאווירה של הסרטון תוך כדי שהם אוכלים בבופה."
3. **Magic phrases.** Pick a few from section 4 that fit the goal.
4. **Voice-over and/or music**, if needed. Some videos need only music, some only voice-over.
5. **Script for approval first.** "תראה לי קודם כל את התסריט, אני אאשר את הכל ואז אתחיל לבצע." He does not want Claude to disappear for an hour of rendering and then discover a problem that one minute of reviewing the plan would have solved.

His simplest first prompt, word for word:

> צור לי סרטון מושן גרפיקס שמראה לי מה אתה יודע לעשות. לך עד הסוף ואל תחסוך במאמץ.

How Claude applies this: when a request is missing a part of the brief, fill it from what is known (ILAY MEAT: goal = a WhatsApp message to check a date; audience = people planning a home event, 10-40 or 50-200 guests) and state the assumption in the plan. Ask Bar only if the project or the desired result is missing.

## 4. The eight magic phrases (ביטויי קסם)

He says these can lift a video "פי 10". Use the Hebrew phrase in briefs and plans; the recipe column says how to build it here.

| # | Phrase (his wording) | What it means | How to build it |
| --- | --- | --- | --- |
| 1 | טיפוגרפיה קינטית | Text that enters the screen in a dynamic, cool way; gives depth to whoever reads along. | `video-codes` #5 (words slam in, scale 2 -> 1 in 0.2 s), and in B-roll reels the animated label in `render_overlays.js` |
| 2 | שרטוט טכני | Grids, nets, blueprint lines that look like they draw themselves. Great for explainer videos. | `video-codes` #4 technique (stroke-dashoffset) with thin lines on a grid |
| 3 | אלמנטים בתלת ממד | Not real 3D, a 3D-like simulation (perspective, depth, shadows). | CSS 3D transforms (perspective, rotateX/Y) in HyperFrames |
| 4 | תנועת מצלמה רציפה | Shots do not cut sharply ("חדה ומגעילה"); the camera seems to move smoothly through all of them, a one-shot feel. | `video-codes` #6 |
| 5 | גימור קולנועי | Slightly rough background, more cinematic lighting, a more professional result. | `video-codes` #1 (grade + vignette + light grain) |
| 6 | מאצ' קאט | A smooth, beautiful transition between two different shots: camera pushing in and out, a rotating effect. | `video-codes` #7 |
| 7 | מסונכרן לביט | Elements move in sync with the music; puts the viewer into the rhythm and energy. | `video-codes` #2 |
| 8 | לך עד הסוף ואל תחסוך במאמץ | Makes Claude use the best of the model. | For us: do the full quality pass (look at frames, fix, re-check) and never ship a first draft. |

## 5. His three tips

1. **Connect an AI generation tool** (Magnific or Higgsfield) for cinematic clips and professional, fluent voice-over. Costs a few tens of shekels a month: Bar must approve before any paid use.
2. **Build an editing skill from day one and keep teaching it.** When a video comes out great: "מעולה. שמור את מה שלמדנו מהסרטון הזה לסקיל שלנו." When it comes out bad: give notes and "תוודא שבסקיל כתובות ההערות האלה." The skill is a set of instructions that grows over time, so Claude learns the person's style and saves time later.
   - How Claude applies this here: after every edit Bar praises or corrects, add a short dated line to the "Lessons learned" section of `ilay-video-editor/SKILL.md` (or to `look-ilay-meat.md` if it is about the look), and say so in the report.
3. **For site/app videos use realistic 3D device models** so the mockup looks real (reflections, lighting).

## 6. Mistakes he warns about

- Letting Claude start a long render without first approving the script and plan.
- Hard, ugly cuts between shots when a smooth camera move or a match cut would keep the video flowing.
- Videos made only of typography and flat elements, with no depth (fix: cinematic clips, 3D-like elements, a cinematic finish).
- A vague prompt with no message, goal or audience.
- Not saving lessons, so every video starts from zero.

## 7. What makes the result professional (his view)

- The right type for the goal, and a brief with message, goal and audience.
- A few chosen magic phrases, not all of them at once.
- Smooth flow: continuous camera, match cuts, motion synced to the beat.
- Depth: cinematic finish, 3D-like elements, real or generated footage, not only flat text.
- Professional voice-over and fitting music where needed.
- The person's own brand kit (logo, colours, design language) in the project folder.
- A skill that improves after every video.

## 8. The workflow Claude follows for every edit (his method + this repo's rules)

1. Read this skill, then `ilay-video-editor` and `look-ilay-meat.md`.
2. Watch the footage first (frames from every shot, as in `ilay-video-editor` step 1).
3. Write the brief in his order: type, message / goal / audience, magic phrases, voice/music.
4. **Always include at least one small animation** (Bar's standing rule): a hand-drawn doodle, a kinetic title or a motion-graphics touch. Pick it from the magic phrases (usually #1 טיפוגרפיה קינטית or a small #2/`video-codes` #4 doodle).
5. Write the script / plan (`edits/<name>/plan.json` + a short Hebrew script) and show it for approval **before** the long render, unless Bar already said to go all the way.
6. Build with the right route, then do the full quality pass ("לך עד הסוף"): frames from every title, no text over faces or food, Hebrew right to left, audio at -16 LUFS.
7. After Bar's feedback, save the lesson into the skills (tip 2).
8. Publishing outside (Instagram, TikTok, ads) and paid tools only after Bar's approval.

## Not covered by his guide

He does not give rules on caption timing, hook length, cut pacing or loudness. For those keep following `ilay-video-editor` (hook in the first second, a change every 1.5-3 s, captions that work without sound) and `video-codes`.
