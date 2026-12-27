# ARTO Draft

A drafting window driven by commands, with a white canvas and no toolbars.

| Menu | Items |
| --- | --- |
| File | New (Ctrl+N), Open (Ctrl+O), Import DWG or DXF, Attach drawing underneath, Save (Ctrl+S), Save as (Ctrl+Shift+S), Project details, Project standards, Specifications, Schedules, Sync with ARTO, Version history, Plot to PDF (Ctrl+P), Exit |
| Edit | Undo, Redo, Cut, Copy, Paste, Paste to original coordinates, Erase (Del), Select all |
| View | Zoom extents, Object snap settings, Command history, AI agent, All commands |

- **Left pane:** properties of the selection, with Hatch, Building and Annotation.
- **Right pane:** Layers with visibility and lock, and blocks by trade shown as previews.
- **Discipline tabs** beside the menu: All layers, Working drawing, Electrical, Plumbing, Structural, Site plan.
- **Level tabs** under the drawing: floors, sections and elevations.
- **Command bar** floating over the foot of the drawing. It takes commands and, for plain words, asks the AI. F2 shows
  more history.
- **Bottom bar:** Ortho, Snap and its points, line weights, units.
- Panes open while the pointer is on them; a selected object keeps its properties open.

Commands are listed in [commands.md](https://github.com/HolagundiWorks/ARTO-Draft/blob/main/docs/commands.md).
