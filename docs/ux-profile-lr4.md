# UX profile: LR4 machine control screen

Copy this file to the FigUI fork's root as `.ux-profile.md`. The VectorLab UX skills read it
before auditing, so the decisions below are treated as settled rather than as failures.

## Product
- Machine control UI for a LowRider V4 CNC (Jackpot3, FluidNC), a fork of FigUI.
- Primary screen: Raspberry Pi Touch Display 2, landscape, 1280 × 720, touch only.
- Phone and desktop layouts come from FigUI and stay as they are.

## Visual system
- Design system: Neon Noir Chartreuse (one chartreuse accent on near-black).
- Colour balance: panel bodies on the black canvas; headers, footers, keys and controls on
  the asphalt surface. Measured on the sample: about 55–62% canvas, 34–38% surface, 2–5% accent.
- Safety colours (owner's rule): magenta for safety, warnings and delete; amber for ordinary
  errors. Alarm is a solid magenta badge, Hold an outlined one; every state shows its word.

## Voice
- **Capitalization: UPPERCASE for buttons, panel titles and the state badge.** A deliberate
  exception to VectorLab's sentence-case default: short labels on a machine panel, set in a
  condensed face. Limits: labels stay at three words or fewer; explanations, alarm text and
  dialog body copy use sentence case.
- Labels verb-first where they are actions (ZERO ALL, HOME ALL, RUN FROM LINE, OPEN FILES).
  Mode toggles (WPOS, MPOS, FINE, CONTINUOUS) and step sizes are not actions.

## Interaction
- Touch targets: 48 × 48 px minimum (about 5.8 mm on the 7" panel; the owner accepts this,
  and gloves are not a design case). Job buttons are 64 px tall.
- Destructive confirmation: **Reset** and **Clear alarm** (both restart FluidNC and lose
  position) ask first, naming what happens, with Cancel focused and Escape cancelling.
  **Abort stays one tap**: stopping a moving machine must never wait for a dialog. This is a
  deliberate safety exception to VectorLab's "every destructive action confirms" rule.
- Icon-only controls carry a tooltip on keyboard focus and on a half-second press (no hover
  on a touchscreen), plus an accessible name. Per-axis keys use visible text instead of icons.

## Motion
- Transitions 150 ms ease-out. The Hold badge's dot pulses while the machine is held, as a
  status signal; it stops under reduced motion.

## Accessibility
- WCAG 2.1 AA. Text 12 px minimum. Colour blindness is not a design case for this screen
  (owner's decision), but every state still carries a word.

## Page type
- A live machine console is not one of VectorLab's ten page patterns. Treat it as its own
  fixed layout (FigUI's landscape tablet shell) rather than forcing a pattern.
