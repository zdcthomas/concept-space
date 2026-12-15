# concept-space

A Claude Code skill that makes an interactive map of the concept space around one idea.

You give one idea. Claude publishes a private artifact page with that idea at the centre and a first ring of similar concepts around it. After that you explore on the page, and the page calls Claude directly.

## What the map does

- **Position has meaning.** Concepts that are near each other are similar. Each direction away from the centre is one kind of change.
- **Two kinds of similarity.** A concept is about the same subject, or it has the same structure in a different subject.
- **Clouds.** Named, dotted outlines group neighboring concepts. A click inside a cloud adds concepts to that cloud. A click outside every cloud adds a new cloud for that direction.
- **Explode.** A concept opens to show its component concepts inside it. You explore them the same way.
- **Shared concepts.** A concept that is on a level and is also a component of an open concept shows one time, on the border, as in a Venn diagram.
- **Overview and chat.** Each concept has an overview and its own chat. The overview and the answers can contain Markdown, math and small SVG diagrams. Concepts that an answer names can go on the map with one click.
- **Complete regions.** When a region is a closed set that the map already holds, Claude adds nothing and the map marks it complete.
- **Edge labels.** Each line says what one concept is to the other.
- **Reorganize.** Claude groups the concepts into clouds again and the page makes a new layout, with an undo.

## Install

As a plugin, in Claude Code:

```
/plugin marketplace add zdcthomas/concept-space
/plugin install concept-space@concept-space
```

Or, to work on the skill, clone the repo and link the skill into your personal skills folder:

```bash
ln -s "$PWD/skills/concept-space" ~/.claude/skills/concept-space
```

Use one method only. With the two together, Claude Code loads the skill two times.

Then ask Claude Code to map an idea, for example "map the concept space around second-price auctions".

## Requirements

- Claude Code with the claude.ai artifacts connector. The page uses the `sample` capability to call Claude and the `db` capability to store the map.

## Files

- `skills/concept-space/SKILL.md`: the instructions for the session.
- `skills/concept-space/assets/map.html`: the map page. It is generic. The concepts are data in the artifact's database.
