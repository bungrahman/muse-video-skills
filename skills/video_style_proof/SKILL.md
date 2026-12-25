# Video Style Proof

## Scope the adaptation before building

- Explain what an outside skill, repo, or reference video does and compare it with the current production method before touching it. Clone or download it read-only only with the user's approval, and do not run its scripts.

- Adapt the visual grammar and technique only. Keep the established characters, cast markers, and production pipeline unchanged unless the user explicitly says otherwise, and leave the source brand names and logos out of the result.

- Name the quality bar the proof will be judged against before building, including any locked rendering standard that already applies to code-rendered video. Load that standard with `muse.read` and treat it as binding on the proof, even when the proof's style or command is new.

## Prove one example at the full standard

- Build one proof first when several styles, locations, or variants are on the table. A still or a few seconds is enough, and the rest wait until the user rates that one.

- Keep the proof short without simplifying how it is made. Render it through the real pipeline at the locked bar, with dense textured geometry and objects that resemble the real thing in silhouette, parts, materials, and scale.

- Never send a flat placeholder, plain shapes, or a quick mock-up as the proof when the locked bar is real-looking 3D. Speed does not lower the bar, and a below-bar proof reads as a failed proof rather than a draft.

- Show 3D assets as a 3D world or studio the user can orbit when the request is for the assets themselves. A flat catalogue of pictures can sit beside it, but it does not replace the 3D view.

- Say plainly before sending anything when the proof cannot reach the locked bar yet, and what is missing. Do not let the user discover a known shortfall by rating it.

## Check the proof before the user sees it

- Extract frames from the final file and look at them at display size. A render log or probe number passing does not pass a frame that looks wrong.

- Check that every named object is recognisable as itself, whole inside the frame with a safe margin, grounded by a contact shadow, and lit by the light the scene claims to have.

- Check that narration and picture agree on each beat. The location, time, weather, event, supporting characters, and evidence props the narration names must be visible on screen, not only mentioned.

- Check that locations genuinely change across a series or batch instead of repeating one set with new poses. Vary the place, time, and weather, and build new sets rather than recolouring the old one.

- Revise internally when any check fails. Send the proof only when it passes the same checks the user would apply.

## Hold the rating gate

- Send a video proof as a download link rather than relying on an in-chat player, and state that it is not posted and not locked as a skill or rule yet. Ask for the user's rating in one short message.

- Own the defects plainly when the user rejects a proof, without defending it. Revise that same proof against the named defects and bring it back for a new rating.

- Treat approval of one proof as the standard for the rest. Raise the remaining styles or variants to that approved example before sending them, instead of sending each at its own lower bar.

- Lock the style as a skill or standing rule, batch it, or post it only after the user rates the proof and says it is OK. Silence is neither approval nor rejection, so do not apply an unanswered proposal to a running slate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prove the hardest style or object first when the user lets you choose. If the hardest one passes the bar, the easier ones inherit a proven pipeline instead of separate guesses.

- Keep the approved proof file and its frames with the project. Later revisions can then be compared against the exact example the user approved.
