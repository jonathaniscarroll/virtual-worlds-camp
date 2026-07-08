# Virtual Worlds Camp

A kid-friendly, character-first adaptation of the [spatial-narrative](https://github.com/jonathaniscarroll/spatial-narrative) geo-story engine, built for **Art Camp: Living Characters & Virtual Worlds**.

---

## What this is

This repo is the digital backbone of a week-long mixed-media art camp. Participants create felted and clay characters, photograph them, pick Mixamo animations, and place them in a shared virtual world that runs in any browser — no app download needed.

The world is built on the same GPS + compass engine as `spatial-narrative`, but redesigned for:
- **Group use on one computer + projector** (no individual devices required)
- **Character cards** instead of text passages — each node shows a character portrait, animation loop, dialogue, and a small inventory of objects
- **Simple facilitator controls** — add a character, set a location, write dialogue, done

---

## Camp week at a glance

| Day | Focus |
|-----|-------|
| Monday | Story world + felting characters |
| Tuesday | Clay objects + character photography |
| Wednesday | Backgrounds + Mixamo animations |
| Thursday | Beach day (facilitator edits) |
| Friday | Final assembly + "Let's Visit Our World" |

---

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Stable base — the spatial-narrative core as inherited |
| `kids-edition` | Active development — kid-friendly UI redesign |

---

## Getting started (kids-edition)

1. Open `index.html` in a browser (must be served over HTTPS for GPS to work)
2. Add character passages to the `story.passages` array in `index.html`
3. Each passage needs: `name`, `image` (URL or relative path), `animation` (Mixamo embed or GIF), `dialogue`, `lat`, `lng`, `radius`
4. Hit **Simulate Walk** to test without leaving the room

---

## Roadmap (kids-edition branch)

- [ ] Replace text passage layout with character card UI (portrait + animation + speech bubble)
- [ ] Add object/inventory display per character
- [ ] Simplify facilitator data entry (form instead of editing JS directly)
- [ ] Larger touch targets and friendlier typography for younger users
- [ ] Optional: indoor/projector mode (click-to-navigate instead of GPS)

---

## Related

- [spatial-narrative](https://github.com/jonathaniscarroll/spatial-narrative) — the original research tool this is based on
- [nscadu.ca/jonathan-carroll/presentations/art-camp-living-characters](https://nscadu.ca/jonathan-carroll/presentations/art-camp-living-characters) — the camp proposal page
