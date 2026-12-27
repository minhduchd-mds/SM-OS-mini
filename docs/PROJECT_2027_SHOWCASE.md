# Project 2027 showcase — SM-OS Mini

## Product story

**A modular embedded systems experiment** for memory-constrained hardware. The portfolio should show why resource ownership matters, not suggest a complete operating system.

| Evidence | Status |
|---|---|
| ESP32-S3 V0.1 boot, board profile, resource registry, GPIO baseline, heap logging and heartbeat | Implemented in [main/main.c](../main/main.c) |
| Offline browser UI with dashboard, project, hardware, USB, storage, terminal and settings views | [Interactive prototype](../ui-prototype/index.html); built-in sample data and local storage, not a live firmware connection |
| Resource supervisor, shared bus broker, dynamic modules, device hotplug and safe-mode recovery | Architecture/roadmap, not a production claim |
| Host test, firmware build, toolchain compatibility and static UI check | CI succeeded for the inspected Dec 26 main commit; check [Actions](https://github.com/minhduchd-mds/SM-OS-mini/actions) for current results |
| Physical board quality, reliability and user testing | Unverified |

## Portfolio structure

1. Hero: a concise title, one-line purpose, “Research prototype” badge and one clear source action.
2. Feature visual: abstract original microcontroller chip illustration or verified prototype screenshot stamped **SIMULATED UI**.
3. Explain three real concepts: hardware ownership, memory diagnostics, modular architecture.
4. Label future architecture separately from present capabilities. A prototype interaction can illustrate a design concept, but should not imply real device execution.
5. Provide a compact source and verification section with README, CI and documentation.

## UI priorities

The current prototype includes deep navigation, a dense dark interface, purple accents and sample project states. An improved showcase can be calmer without changing firmware. Lead with one diagram, short evidence-backed statements, and a content-first resource status panel. Keep resource diagnostics and project controls separate; show status provenance prominently. Preserve existing icon semantics, use original vector artwork, and do not invent device metrics.

## OMUI Cloud Blue — proposed visual direction, not an implemented application screen

Apple's guidance on [materials](https://developer.apple.com/design/human-interface-guidelines/materials), [typography](https://developer.apple.com/design/human-interface-guidelines/typography), [buttons](https://developer.apple.com/design/human-interface-guidelines/buttons) and [accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) informs an original design; no Apple artwork or interface is copied.

- White canvas #FFFFFF; neutral background #F5F7FA; primary text #152238; secondary #52647A; accent #155BD7; cool border #DCE5F1. Dark documentation and charts may remain dark for readability. No purple gradients.
- 28–32px feature-panel corners, 20px cards, 14px controls; 8px spacing grid. Avoid excessive nested cards.
- Restrained glass for navigation or transient controls, opaque content surfaces behind dense text and graphs. Provide a solid fallback.
- Use an original stroke icon set (24×24, round caps/joins) with explicit labels on consequential actions; reserve “+” for a contextual add operation, never for unexplained navigation.
- 16px default copy, 14px secondary copy, 24–32px section titles; responsive hero 36–64px. Maintain heading levels and wrap at zoom rather than clipping.
- One visible primary action per task; secondary actions use understated outlines or text. Focus rings, pressed/loading/disabled/error and empty states must remain distinct. Never communicate state by color alone.
- Target 44×44px touch hit areas, 4.5:1 normal-text contrast and 3:1 non-text controls, keyboard access, 200% zoom and reduced-motion fallback. Verify contrast in each actual rendered context, including glass.

## Acceptance before any showcase release

- Verify desktop and mobile viewports (1440, 1024, 390, 320 CSS pixels), 200% zoom, keyboard navigation, visible focus, reading order and contrast.
- Record a real screenshot only after the reviewed version renders; otherwise label the visual “Concept illustration” or “Simulated UI”. Never present a mockup as an implemented product.
- Keep source navigation usable without JavaScript, preserve the project's original README and link only verified destinations. No claims about performance, hardware validation or release availability without evidence.
- This branch changes documentation only. Proposed visuals, usability checks and production deployment are separate gates.
