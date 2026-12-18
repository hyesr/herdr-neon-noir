# Changes from Herdr

These files are derived from Herdr app 0.1.13, were changed in November
2026, and were brought up to Herdr app 0.1.21 on 18 December 2026. Modified
JavaScript files carry a header comment. JSON files can't hold comments, so
this list covers them.

## Across all modified mods

- Corners squared
- Labels and headings changed to uppercase, some with a `//` prefix
- Cyan accent bars and borders added
- Spinners and status dots replaced by signal bars
- Mod paths and overlay names changed to the `nn-` clones
- `mod.json`: `cloned_from` added, and `frame: "none"` for popups

## Files by origin

| File | Derived from | Other changes |
|---|---|---|
| `layouts/neon-noir.json` | `main` layout | New colours, fonts and pane style; uses the `nn-` mods |
| `mods/nn-agents` | `agents` | Peek opens a custom window instead of `terminal.peek` (listed agents still go to their pane) |
| `mods/nn-changes` | `changes` | Cyan commit button |
| `mods/nn-confirm` | `confirm` | Used for close prompts |
| `mods/nn-files` | `files` | Styling only |
| `mods/nn-machine-add` | `machine-add` | Styling only |
| `mods/nn-menu` | `menu` | Opens the `nn-` dialogs for close and rename, panes included |
| `mods/nn-new-menu` | `new-menu` | Opens `nn-worktree` |
| `mods/nn-palette` | app `frame/palette` | Opens the `nn-` dialogs and screens, pane rename included; Settings stays Herdr's own |
| `mods/nn-pane` | `pane` | Focus marker and signal bars added |
| `mods/nn-peek` | `peek` | Close uses a saved window id; signal bars added |
| `mods/nn-picker` | `picker` | Deleting a tab goes through `nn-confirm`; signal bars added |
| `mods/nn-prompt` | `prompt` | Used for rename prompts |
| `mods/nn-spaces` | `spaces` | Opens `nn-menu` and `nn-machine-add`; adds status notches, changed-file and upstream labels; local repos in view are checked again after 30 seconds instead of 60, through the mod's own queue; a detached HEAD shows no `↑?` |
| `mods/nn-tabs` | `tabs` | Opens the `nn-` menus and dialogs; handles this layout's keys; an unnamed tab without a telling agent title shows as `CH.01` |
| `mods/nn-workspace-chrome` | `workspace-chrome` | Logo replaced by a text mark with a still cursor; opens the `nn-` screens |
| `mods/nn-workspace-status` | `workspace-status` | Opens `nn-palette`; adds `NODE:LOCAL`, the `SIGNAL` meter, a clock, and on macOS `RAM`, `CPU` and `NET` |
| `mods/nn-worktree` | `worktree` | Styling only |

## Updated to Herdr 0.1.21

Every clone was compared with its 0.1.21 original, then checked with
`herdr-app check` and tried in the app. Eight originals changed since 0.1.18
(`changes`, `files`, `menu`, `new-menu`, `workspace-chrome`,
`workspace-status`, `worktree` and the app's `frame/palette`); the rest are
unchanged, so only `cloned_from` moved. Fixes brought in:

- Shortcut labels use Herdr's new formatter, so the same key reads the same
  everywhere (menus, the + menu, the status line, the palette's key chips).
- Files and Changes accept the `bare` prop (no frame, shorter header); Files
  joins paths safely when the root ends in a slash and reads WSL folders.
- Worktree shows the real git error instead of "not a git repository", and
  reads its two git queries in parallel.
- The + menu starts agents in unnamed tabs, so the tab follows the program.
- The Settings dot in the sidebar also shows when an update is available.

Not taken: Herdr 0.1.19's new `main` layout (the `sheet-*` mods, layout
options, no status row). Neon Noir keeps its own layout and mods.

## Updated to Herdr 0.1.18

Every clone was compared with its 0.1.18 original. The large ones
(`nn-agents`, `nn-changes`, `nn-files`, `nn-machine-add`, `nn-palette`,
`nn-spaces`, `nn-worktree`) were rebuilt from the original with the restyle
put back; the others had the fixes copied in. `cloned_from` now says 0.1.18.
Fixes brought in, among others:

- Files and Changes share one git scan, slow down on big repositories and
  pause while the window isn't in front. The diff keeps tab indentation and
  uses the terminal font size.
- Remove worktree refuses a main checkout, says when a worktree is locked,
  and waits for the space's programs to stop. New worktree honours
  `worktrees.directory`, names folders for non-Latin branches, and takes the
  keyboard after a slow load.
- Panes can be named: `Rename` heads the pane menu and the header shows the
  name.
- A tab Herdr named follows its agent's session title. Scrolling over the tab
  bar moves one tab at a time, and the bar keeps the active tab in view.
- The agents list keeps sub-agents' own status, names agents that share a
  tab, marks the focused one on the rail, and drops the old "stay in Done"
  hold.
- Spaces: git checks run six at a time with folder watches, the active space
  stays in view, emoji avatars, `.bare` repos, machine login guidance and the
  "agents stop when you disconnect" warning.
- The palette takes entries from mods' `palette` lists, offers only themes
  that fit the window, and shows ⌘ only on macOS.
- Peek's keep puts the terminal in a space on its own machine. The picker's
  earlier rows work from the keyboard and its `Esc` can be clicked.
- Add machine lists added machines apart, shows copyable commands instead of
  opening a setup terminal, and warns about logout on Linux.
- Damaged saved values no longer hide the sidebar, tab bar or agents list.

Also in this update: the worktree and add-machine dialogs got the same
uppercase `//` titles as the other popups.

## New files

- `mods/nn-menu/ask.js`, `mods/nn-palette/ask.js`, `mods/nn-picker/ask.js`
  and `mods/nn-tabs/ask.js`: open the styled rename and close dialogs, for
  panes, tabs and spaces
- `mods/nn-*/signal.js`: agent status as three animated bars
- `mods/nn-*/hud.js`: corner marks for popups
- `themes/neon-noir.json`: terminal colours
- `keys.json`: this layout's key bindings
- `layouts/neon-noir.svg`: the layout's Settings picture
