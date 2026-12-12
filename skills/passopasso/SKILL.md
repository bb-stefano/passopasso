---
name: passopasso
description: MUST be used before writing any code that builds something new, in any project: a feature, page, component, app, script, pipeline, job, integration, or a refactor that adds behaviour. Invoke it first, before planning in detail or editing files, even when the request seems small or the user did not mention it. Not for one-line fixes, copy or style tweaks to something that already exists, or plain questions. Breaks the work into phases, saves an accurate HTML mockup of each phase (static, animated, or a process visualization) in the project's passopasso/ folder, and asks the user whether to pause for approval at every phase or build straight through.
---

# Passopasso

"Passo passo" = step by step. Every new build is split into phases, and every phase gets an HTML mockup of
what it will produce, saved in the project before that phase is built.

## 1. Plan the phases

Break the request into phases, each one ending in something that can be seen or checked. Usually 2–6. For each
phase write one line: what gets built, and how it will be verified.

## 2. Ask the mode, before any implementation

Show the phase list, then ask one question (with a multiple-choice question where available):

- **Pause at each phase**: build the mockup of phase N, stop, and wait for approval (or changes) before
  implementing it. Then mockup N+1, and so on.
- **Build straight through**: implement every phase without stopping, still saving each phase's mockup before
  building that phase.

Do not write implementation code before the answer. Reading code to plan the phases is fine.

## 3. Mockups

One self-contained HTML file per phase (inline CSS/JS, no external fetches, opens by double-click), saved in
`passopasso/<YYYY-MM-DD>-<feature-slug>/` at the project root:

```
passopasso/2026-12-10-ask-card/
  index.html            links to every phase, with its status (planned / approved / built)
  phase-1-<slug>.html
  phase-2-<slug>.html
```

Each mockup starts with a header: the phase number and name, one or two sentences on what it builds, and
what is out of scope.

What the mockup shows depends on what the phase builds:

| The phase builds | The mockup is |
|---|---|
| UI that doesn't move (page, form, card, email, document) | A static, faithful render: real copy, real data shapes, the project's real fonts, colours, spacing and components (read them from the code, don't invent a style). Show states that matter: empty, loading, error, mobile width. |
| UI with motion or interaction (animation, transition, drag, typing, hover) | An animated mockup with CSS/JS that plays the motion at real speed, with a replay control. Interactive elements respond. |
| No UI (API, job, data pipeline, migration, script, integration, refactor) | A visualization of the process, in whatever form explains it best: a flow or sequence diagram (inline SVG), an animated walk-through of a request or a record moving through the system, before/after data tables with real-looking sample rows, a timeline of a scheduled job, a state machine. Name the real files, functions, tables and endpoints it touches. |

Accurate means: someone approving the mockup is approving what will actually ship. If the build later has to
differ from the mockup, update the mockup and say what changed.

## 4. The loop

For each phase:

1. Write the mockup and update `index.html`.
2. **Pause mode:** give the user the file's full absolute path (or send the file, where the tool allows),
   a two-line summary, and stop. Build only after approval; if they ask for changes, revise the mockup first.
   **Straight-through mode:** go on without stopping.
3. Implement the phase and verify it (tests, build, a look in the browser for UI).
4. Mark the phase built in `index.html`.

At the end, list the phases with their mockup paths and what was verified.

## Notes

- The `passopasso/` folder is documentation for the user. Don't commit it unless they ask; if the project is a
  git repo and git doesn't ignore it yet, ask once whether git should ignore it.
- The mockups follow the project's own rules (brand colours, no outlines, real copy, no invented customer
  results) just like the real build.
- Mode chosen once per request; the user can switch mid-way ("go ahead without stopping", "pause from here").
