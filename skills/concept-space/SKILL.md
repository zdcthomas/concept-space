---
name: concept-space
description: Make an interactive map of the concept space around one idea, published as a private artifact page. The map shows concepts that are similar to the idea, either about the same subject or with the same structure in a different subject. On the page, a click on an empty point makes Claude add the concepts that belong in that region, and a selected concept can be exploded into its component concepts, which show inside it and can be explored the same way. Use this skill when the user asks to explore, map, expand or brainstorm around an idea or concept, asks for a concept map, idea map or mind map of a subject, asks "what is similar to X", "what else is like X", "what is adjacent to X", wants analogies or structural parallels for an idea, or wants to break a concept into its parts and explore them, even if they do not say "concept space".
---

# Concept space

The user gives one idea. You publish a map page with that idea at the centre and a first ring of similar concepts around it. After that the user explores on the page, and the page calls Claude directly. You do not stay in the loop for each click.

The page is `assets/map.html`. It is complete and generic. Do not edit it for one map: the concepts are data in the artifact's database, not markup.

## How the map works

Know this before you write the seed, because the seed sets the geometry that all later exploration uses.

- **Position has meaning.** Concepts that are near each other are similar. Each direction away from the centre is one kind of change to the start concept. The distance from the centre says how different a concept is.
- **A click on an empty point** sends the nearby concepts and the geometry of the point to Claude: between two concepts, beyond a concept, or nearer the centre than a concept. Claude names what that region means and adds three concepts there.
- **Clouds** are named, dotted outlines around groups of neighboring concepts. A click inside a cloud adds concepts to that cloud. A click outside every cloud asks Claude for a new cloud: a new category that fits that direction, with its first concepts. Thus leave open space between the clouds of a seed, and do not put all concepts in one large cloud.
- **Overview and chat.** For the selected concept, the page can ask Claude for a two-paragraph overview, and the user can ask questions about the concept in a chat that the map keeps for that concept. The overview and the answers are rich: Markdown, math, and a small SVG diagram when a picture helps. The one-sentence summary stays plain text, because the page puts it in each prompt. After each answer, the page offers the new concepts that the answer names, and the user adds them to the map with one click.
- **A region can be complete.** When a click finds a closed set that the map already holds, Claude adds nothing, the page says why, and the cloud shows "complete".
- **Reorganize** asks Claude to group the concepts into clouds again and to give each cloud a direction. The page then makes the new layout: the clouds go around the centre in that order, and in each cloud the more similar concepts are nearer the centre. "Undo reorganize" brings the old layout back until the page reloads.
- **Explode** asks Claude for the 4 to 7 component concepts of a concept. They show inside it, in a space of their own, and a click on an empty point in that space explores the components.
- **Two kinds of similarity** have two colors. `topical` is a concept about the same subject. `structural` is a concept from a different subject that has the same underlying structure. The structural concepts are the reason to make a map and not a list, so give them real thought.

A seed with good geometry makes each click meaningful. A seed where the positions are arbitrary makes "direction" mean nothing.

## Steps

### 1. Fix the start concept

Use the idea in the user's words. If the conversation gives context for it (a project, a design problem, a document), use that context to choose which neighbors matter. Do not ask the user to refine the idea: a rough idea is a good start, and the map is the tool that refines it.

### 2. Write the seed

Write one root concept and 9 to 12 neighbors. Do this yourself, with care. It is the one part of the map that gets your full attention and the full conversation context.

1. Choose 3 to 5 **axes of variation**: the different ways to change the concept. Examples: more abstract, a different mechanism for the same goal, the same mechanism in a different domain, the historical precursor, the opposite. Fit the axes to this concept. Do not reuse a fixed set.
2. Give each axis a compass direction. Put its concepts along that direction, with the more different concept further out. Each axis is one **cloud**: give it a category name of 2 to 4 words, for example "Types of auctions". The page draws a dotted outline with that name around the concepts of the cloud.
3. Make about half of the neighbors `structural`. Prefer specific, real, named concepts to categories: "Vickrey auction", not "auction types".
4. Do not fill a closed set with weak concepts. If an axis has a fixed number of members, give exactly those members and set `full` to `true` on each. A map with 7 exact neighbors is better than a map with 12 where 5 are a stretch.
5. Write a one-sentence summary for each concept, 28 words maximum, that says what it is and how it is similar.

Coordinates are in pixels. The root is at (0, 0). Put neighbors 180 to 420 from the centre, with 120 or more between two neighbors. The y axis points down.

### 3. Publish the page

Copy `assets/map.html` to a folder that the session can read, for example the session scratchpad, with the name `index.html`. `publish_files` refuses a path in the skill folder. Then publish the copy as a new artifact with `publish_files` (`as: index.html`, the absolute path of the copy, `title` "<Concept> concept space", `icon` "map").

### 4. Declare the capabilities

Call `declare_capabilities` with the slug, the `version` from the publish result as `base_version`, and:

```json
{"sample": {}, "db": {}}
```

`sample` lets the page ask Claude. `db` stores the map, so that it is still there on the next visit. The database accepts writes only after this step.

### 5. Write the seed to the database

Call `db_write` one time with one `set` op for each concept, in the collection `nodes`. The root has the document id `root`. Give the neighbors short ids with letters and digits only, for example `s01`, `s02`.

```json
{"op": "set", "path": "nodes/root", "data": {"parent": "", "label": "Second-price auction", "summary": "The highest bidder wins and pays the second-highest bid, so the best bid is your true value.", "rel": "root", "x": 0, "y": 0, "links": [], "open": false}}
{"op": "set", "path": "nodes/s01", "data": {"parent": "", "label": "Vickrey-Clarke-Groves", "summary": "Generalizes the second-price rule to many items: each winner pays the harm that they cause to the other bidders.", "rel": "topical", "cloud": "Truthful mechanisms", "x": 210, "y": -160, "links": ["root"], "why": {"root": "generalizes"}, "open": false}}
```

Fields:

| Field | Value |
| --- | --- |
| `parent` | `""` for the top level. The id of the enclosing concept for a component. |
| `label` | 1 to 4 words. |
| `summary` | One sentence. |
| `rel` | `root`, `topical`, `structural`, or `part` (a component inside another concept). |
| `x`, `y` | Pixels, relative to the centre of the enclosing space. |
| `links` | Ids of related concepts in the same space. The page draws a line for each. Link each neighbor to `root`, and to another neighbor where the relation is strong. |
| `cloud` | Optional. The name of the cloud that the concept belongs to. Concepts in one space with the same name share one cloud. The root has none. |
| `more` | Optional. The overview of the concept, as Markdown. It can contain math as LaTeX between `\(` and `\)` or between `$$` and `$$`, and one diagram as an SVG in a fenced block that starts with ```` ```svg ````. The SVG must use only `currentColor`, so that it is readable in the light and dark themes. The page sanitizes all of it. The "Give me an overview" button on the page fills it. |
| `chat` | Optional. The chat for the concept: a list of `{"role": "user" or "assistant", "text": "..."}`. The page fills it. Do not write it in a seed. |
| `shares` | Optional. On a concept with components: ids of concepts on the same level that are also its components. The page shows each one time, on the border of the open concept, as in a Venn diagram. Do not make a second concept with the same label. |
| `full` | Optional. `true` on the concepts of a cloud says that the cloud is a closed set and is complete. `true` on a concept with components says that its components are complete. The page shows "complete" and tells Claude to add nothing there. |
| `from` | Optional. The id of the concept whose chat this concept came from. |
| `why` | A label for each line: an object from the id of a linked concept to 1 to 3 words that say what this concept is to that concept, for example `{"root": "generalizes"}`. Give one for each id in `links`. A line with no label tells the user nothing. |
| `open` | `true` shows the components of the concept inside it. Use `false` in a seed. |

### 6. Give the user the link

Say in one or two sentences what the map holds and which axes you used, because the axes tell the user what each side of the map means. Then give the link. Tell them the first click asks for permission to call Claude.

## Later work on a map

The map is data, so a session can read it and add to it when the user asks.

- **Read the map:** `db_list` on the collection `nodes` with the artifact's slug. Each document is one concept.
- **Add concepts from the session:** `db_write` with new `set` ops. The open page shows them immediately. Use this when the user wants concepts that need research the page cannot do, for example from a web search, from files, or from subagents. To add components to a concept, set `parent` to its id and `rel` to `part`, place them within 130 of (0, 0), and `merge` `{"open": true}` into the parent.
- **Reorganize from the session:** when the user asks you to re-layout a map, read it with `db_list`, decide the clouds and the positions with the rules in "Write the seed", and send one `merge` op for each concept with its new `x`, `y` and `cloud`. Each op needs `ifVersion` from the read. Change only concepts that have the same `parent`: each exploded concept has its own space. Do not move the root.
- **Change the page for all maps:** edit `assets/map.html` in this skill. A map that is already published keeps its old page until you republish the file to its slug with `base_version`.

Each map is one artifact. For a new start concept, publish a new artifact. Do not reuse the slug of a different map.
