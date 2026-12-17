# animation-doctor — a Claude Code skill

Find what is wrong with a character animation in Blender and pick the fastest correct repair.

`animation-doctor` is a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills). Claude drives Blender through a Blender MCP server, runs the diagnostic script on your actions and gets back a ranked list of problems: value, limit, frame, likely cause and fix. Then it repairs the cause layer by layer (rig → shared poses → motion design → timing/physics → curves → skinned layers → delivery) and re-scans.

## What it checks

| Code | Problem |
|------|---------|
| `pen` | limb inside the torso or the other limb |
| `poke` | one skinned layer (clothes, body) showing through another |
| `hyper`, `stretch`, `bend` | locked elbows/knees, limbs held at full reach, wrists/ankles beyond their range |
| `hinge_step`, `pop`, `speed` | joint angle jumps, one-frame spikes, segments moving faster than a body can |
| `flip`, `scale` | quaternion sign flips, animated bone scale |
| `slide`, `floor` | planted feet sliding, feet below the ground |
| `zmp`, `com` | balance and physics: zero-moment point outside the feet, centre of mass accelerating harder than legs or gravity allow |
| `seam`, `drift` | start/end pose mismatch, body travelling while the root bone stays put |

The script only reads; it never changes the .blend file. Limits scale with character height.

## Install

```bash
git clone https://github.com/santex85/claude-skill-animation-doctor ~/.claude/skills/animation-doctor
```

Start a new Claude Code session; the skill shows up as `animation-doctor`.

Needs Blender with an MCP server that can execute Python (for example the Blender MCP add-on), and a humanoid armature.

## Use

Ask Claude, for example:

- "Check all animations in this file with animation-doctor and fix what it finds."
- "Make a step-in sword attack; use animation-doctor for the acceptance criteria."

Or run the script yourself in Blender's Python console:

```python
import os; g={}; exec(open(os.path.expanduser("~/.claude/skills/animation-doctor/scripts/anim_doctor.py")).read(), g)
g['diagnose_all']()                 # one line per action
R = g['diagnose']("ActionName")     # ranked findings with cause and fix
```

## Contents

| Path | What |
|------|------|
| `SKILL.md` | the loop, layer table, rules Claude follows |
| `scripts/anim_doctor.py` | rig-agnostic diagnostics |
| `references/triage.md` | finding → cause → repair, with techniques |
| `references/pitfalls.md` | errors and dead ends from a real production case |
| `references/review-renders.md` | ID-colour stills, contact sheets, slow-motion orbit video |
| `references/recipe-weapon-attack.md` | worked example: two-handed attack with a step and root motion |

## Status

Tested on one UE-style humanoid rig (MakeHuman/MPFB mesh) with eight actions. Bone-name mapping for Mixamo and Rigify is built in but not yet tested on real files; if the detected role map misses a limb, add its names to `ROLES` in the script. Non-humanoid rigs get only the curve and layer checks.

## License

MIT
