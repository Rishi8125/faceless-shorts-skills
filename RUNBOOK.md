# RUNBOOK — Nova Bites Daily Shorts Pipeline

Tested lessons for the daily render-and-publish task. Keep this in sync with the skill's SKILL.md.

## Cloud rendering (task runs with your PC off)

- **Whisper downloads may be blocked in the cloud:** use `words_from_lines.py`; never run `estimate.py` after `voice.py`.
- **Render in the cloud:** `SOFTWARE_GL=1 QS='&res=0.6&aa=0&shadow=1024' FPS=24` (~0.4 s/frame).
- Foreground commands cap at 10 minutes, so run renders with `nohup` and poll for completion.
- Frame is 1080x1920, 30 degree fov, so the visible width is only ~0.56 x height: pull cameras back, avoid blown-out brightness, keep faces and the caption zone (y 1250-1550) clear.

## Daily publish steps (from the scheduled task prompt)

1. Clone the repo; read `RUNBOOK.md` and `SKILL.md`.
2. Find a trending, non-repeated viral topic (web search; science, space, body, history, survival, "what if"; check `_published.md`).
3. Pick the best style; read its `STYLE.md`; write a ~100-word script (hook question, twist, looping last line; sourced facts in `script.json`); title under 60 characters ending in `#shorts`. Final spoken line always: "Follow for more space facts that sound fake but aren't." with "NOVA BITES" shown on screen.
4. Build with the skill defaults (voice `am_michael`, built-in music); run full QA (contact sheet, look at every frame, fix, re-check). Never publish unchecked.
5. Hand off: push the mp4 to the repo's `handoff` branch; Zapier GitHub `Get File Contents` (ref `handoff`) for `download_url`; Zapier YouTube Upload Video with that URL: public, title unchanged, 1-2 sentence description plus 3-5 hashtags, 5 tags, category Science & Technology (28) or Education (27), made for kids false.
6. Log to `_published.md`, commit, push. Report title, link, QA fixes. On any failure, name the step and do not publish.
