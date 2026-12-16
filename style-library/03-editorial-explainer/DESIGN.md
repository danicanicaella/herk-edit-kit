# Style 1 · Editorial Explainer

Source of truth: `style-references/style_1/STYLE.md` (full spec) and the reference reel (720x1280, 23.976 fps, 79 s;
not committed). Studied again on 2026-12-09 from 40 frames at 2 s intervals: title over speaker 0-2 s, hook keyword
4-6 s, paper diagram world 8-28 s, back on camera 28-38 s, named theory + expert 40-50 s, jar metaphor 44-50 s,
network diagrams 52-62 s, keyword payoffs + series card 64-78 s.

## Look
- Talking head, locked off, warm muted room; energy comes from typography and full-screen paper diagrams.
- Giant ultra-condensed caps (Anton) in burgundy-red; italic serif (Instrument Serif) for captions, lead-ins, labels.
- Paper scenes: off-white, red "You" pill, black people dots, dashed/solid lines, small italic pills, built on the spoken word.
- Palette: see tokens.css. Never more than the two type families.

## Hook (owner choice, saved from Reel 15)
- Default opening hook: condensed red type (Anton, `--ee-hook` #C3161C, leading .95, letter-spacing .5 px, light shadow) straight on
  the footage, NO tag boxes, left-aligned at x 65, top 300; small white italic serif kicker above it (46 px, soft shadow), like
  "This isn't about being" over "ANTISOCIAL". Card: `cards/tier1/t1-hook.html`.
- Size (owner: "not too big, make it clean"): two lines at up to 112 px with a 6 px gap (lines never touch), one line up to 124 px. It must clear the head (check snapshots when she leans in); drop
  any footer label that lands on hair.
- Each big line slams in on its spoken word (scale 1.6 -> 1, power4.out 0.24 s, origin left), impact on the first, whoosh on the
  next; slow push (1 -> 1.035) while it holds; captions are hidden while the hook shows. Use the same look for the CTA
  ("Comment the word" + "AFFORD"), then settle into a compact red tag with captions under it.
- Mid-video motion that worked with it (Reel 15): count-up numbers, item pills popping on each spoken word, a budget-bar split,
  and a full-screen paper takeover (stacked two-tone title, illustrated jar, red pills) for the key metaphor.

## Captions
- Word-by-word build, one short phrase at a time, white italic serif with a soft shadow, no background box (owner preference).
- Keyword mode: giant red condensed keyword with small italic lead-in.

## Motion
- Pop-in 0.25-0.35 s back.out(1.6); sharp-but-clean source cards use power4 (no bounce); removals fade to grey.

## Sound
- Voice leads. NO background music, ever (owner rule): mix with NO_MUSIC=1; sound effects only. Quick sweeps on entries; whoosh on wipes;
  thud on stamps. Never the HeyGen "pop" (id 3f7016321284f57b).

## Owner preferences learned across reels (apply by default)
- Text never over a face; keep inside Meta's Reels safe zone (top 14%, bottom 35%, sides 6%); track faces per shot.
- Bold text burgundy; captions white, no background; intentional short lines, not wordy.
- Keep the original raw footage untouched (owner rule): composite on the raw iPhone HDR (HLG) files directly. HyperFrames renders the graphics as a transparent layer (`--format mov`, page background transparent, video hidden); ffmpeg picks the kept frames from the raw HEVC and lays the graphics on top (sRGB -> HLG, white at about the scene's whites, alpha taken from the original layer), then encodes HEVC Main10 with HLG tags. No tone-mapping, no SDR conversion, no filters (reel-v14 build/compose_hdr.py). Colour-manage photos (Display P3 -> sRGB).
- Never clip soft word endings: follow tails to near-silence before a cut; re-transcribe trimmed joins to confirm.
- When a figure is quoted, find the public source, screenshot it, highlight the spoken line, red stamp, sharp clean motion.

## Cards
- `cards/tier1/t1-hook.html`: opening/CTA hook, big red condensed lines + white italic kicker, no boxes.
- `cards/tier1/t1-keyword.html`: giant burgundy keyword + italic lead-in over footage.
- `cards/tier2/t2-source.html`: article screenshot card, red marker highlight, red stamp.
