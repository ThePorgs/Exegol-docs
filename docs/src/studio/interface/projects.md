# Projects

A project is one engagement. It holds the containers you work in and everything produced along the way: sessions, kill chains, findings, campaigns, project memory, project rules, skills and hooks. One project is active at a time; switching swaps the whole cockpit.

Community users can create up to **2** projects and **3** sessions per project. 

Pro and above are unlimited <Badge type="pro"/><Badge type="team"/><Badge type="enterprise"/>

| Feature | Description |
| ------- | ----------- |
| What a project scopes | Sessions, [kill chains](/studio/behavior/kill-chains), [findings](/studio/knowledge/findings), campaigns, project memory, project [rules](/studio/knowledge/rules), [skills](/studio/knowledge/skills), [hooks](/studio/knowledge/hooks), ... |
| [Project page](#project-page) | Overview counts, workstation, folders, memory and campaigns |
| [Containers](#containers) | Storage container, attached container, and the rest of the list |
| [Host paths and files](#host-paths-and-files) | Workspace, linked folders, drag and drop. Index on host, engagement data in the container |

## Project page

Open Settings → **Projects**, then a project. The page is one scrollable surface:

| Block | What you see |
| ----- | ------------ |
| Overview | Sessions (count and message total), findings by severity when enabled, kill chains, and harness assets (skills, rules, agents). Each row jumps to the matching Settings page or editor. |
| Workstation | Linked containers and which one is primary. |
| Container folders | Folders from the container shown in the Explorer. |
| Project memory | Short notes for later sessions ([below](#project-memory)). |
| Campaigns | Resume and attention for open campaigns ([below](#campaigns)). Beta. |

## Containers

A project holds an ordered list of Exegol containers. The **first** stores the project's sessions. A run acts in the container that session is attached to. With one container those are the same box. With several, where a new session runs is **Attached container** on [Sessions](/studio/interface/sessions). You can reorder the list and change which is first without rebuilding the project. Reordering does not move a session that already exists.

Create a project from Settings → **Projects** (**New project**), then **link** a running container. Create, start, and stop from [Workstation](/studio/interface/containers), or from the [wrapper CLI](/wrapper/).

## Host paths and files

Exegol usually bind-mounts `/workspace` to a folder on the host.

The Explorer shows **one root per container**, named after the container, with that container's folders nested under it. `/workspace` is there. Add more from the project page (**Container folders**) or from the Explorer (**Add container folder**).

A badge on each root says where it lives: **C** for a container root, **H** for a host folder (the pinned Exegol folder, a folder you linked, or `/workspace` opened as a host folder). The tooltip names the container. Folders you opened yourself carry no badge.

**Search in Container** searches a container folder with `rg` inside that container. Find in Files does not cover those roots.

**Link a folder** attaches a folder of your own (report drafts, client docs) to the Explorer.

**Drag and drop** files between containers and the host. A move between a folder served from the host and one served through `docker exec` is refused. Copy that item instead.

Project index (name, id, container list) under `~/.exegol-studio/` on the host. When the wrapper uses `EXEGOL_HOME`, Studio follows that configuration directory for wrapper-owned paths the same way the CLI does.

Client findings evidence you share into the container, command history and session transcripts stay with the project container. Private findings and project memory stay on the host.

See [wrapper workspace](/wrapper/#workspace).

## Project memory

On the project page, **Project memory** keeps short notes for future sessions: decisions, corrections, preferences and open questions.

| Mode | What sessions may do |
| ---- | -------------------- |
| Off | No recall and no save. |
| Read shared notes | Search shared notes only. |
| Read and propose notes for review | Search, and save private proposals you review later. |
| Read and save shared notes automatically | Search and save shared notes while working. |

Notes start shareable with the project's sessions unless you mark them private. **Share with project AI** / **Make private** changes access later. Checkpoint drafts from a campaign can become memory notes; they start private and keep a link to the source checkpoint.

Storage is on the host under `~/.exegol-studio/project-memory/`. Deleting the project removes its note store. Keep secrets out of notes; Studio rejects recognizable credential formats as a best-effort filter.

## Campaigns <Badge type="new"/>

Campaigns structure work across sessions: work items, checkpoints, linked sessions and findings, scope coverage and session activity. They are a **beta** feature and may still change.

From the project page, **Manage** opens Campaigns. Resume and attention for open campaigns also appear on the project page.

| Action | Effect |
| ------ | ------ |
| New / Edit | Title, scope, objective and status. Creating can copy work item titles from another campaign as a template. |
| Archive / Restore | Archived campaigns are read-only until restored. |
| Remove | Permanently deletes an **archived** campaign. Linked sessions and findings stay in the project. |

Use checkpoints to hand off progress, draft memory notes from a checkpoint, and review findings or checkpoints since the last review mark.
