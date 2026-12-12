# Passopasso

*Passo passo* is Italian for "step by step". This plugin gives Claude a building method: before it builds
anything new, it splits the work into phases and shows you an accurate visual mockup of each phase first.

## What it does

1. **Plans the phases.** Every new feature, page, script, data flow or integration is broken into 2–6 phases,
   each ending in something you can see or check.
2. **Asks how you want to work.** Pause at every phase and approve its mockup before Claude builds it, or let
   Claude build straight through while it still documents every phase.
3. **Saves a mockup per phase** as a self-contained HTML file in `passopasso/<date>-<feature>/` in your
   project, with an `index.html` that tracks each phase as planned, approved or built:
   - user interfaces get a faithful static render in your project's real fonts, colours and copy;
   - motion and interaction get an animated, clickable mockup;
   - work with no interface (APIs, jobs, data flows, migrations) gets a visualization of the process:
     flow diagrams, animated walk-throughs, before/after data, timelines.

Approving a mockup means approving what will ship: if the build has to differ, Claude updates the mockup and
tells you what changed. Small fixes and copy tweaks to existing work skip the method.

## Privacy

Passopasso is made only of written instructions for Claude: it contains no code and no connectors.

- It does not collect, read or store personal data, and it has no server of its own. Nothing is sent to the
  author or to any third party.
- The mockups Claude writes are HTML files in a `passopasso/` folder inside your own project, on your own
  machine. They are yours to keep or delete, and they load nothing from outside the file.
- Your conversations with Claude are governed by Anthropic's own privacy policy, not by this plugin.

Questions: contact the author, Stefano Roncari.

## License

MIT, © 2026 Stefano Roncari.
