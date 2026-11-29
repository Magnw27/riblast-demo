# RipBlast

RipBlast is a web interface for ordering numbers and tracking order status/OTP updates through the existing admin Telegram workflow.

## Brand and interface

- Brand mark: `/logo.svg` (silver geometric RipBlast emblem)
- Palette: graphite surfaces, silver controls, neutral text
- Navigation keeps **Home / Tentang** separate from **Order / Contact**
- Responsive layout includes mobile touch-sized controls and a compact bottom navigation
- Motion is limited to short content reveals and control feedback; decorative infinite animation is disabled
- Respects `prefers-reduced-motion`

## UI direction

**Product:** order and track number requests with status updates shown in the web dashboard.

**Character:** precise, restrained, technical.

**World:** dark graphite instrument panel with machined silver details.

**Moments:** the metallic emblem and the live order/status area.

**Signature:** the angular silver mark inside a hexagonal outline.

## Existing service behavior

The redesign keeps the existing static HTML pages, client-side scripts, API routes, order flow, account pages, and Telegram-backed admin workflow. Do not replace production API behavior with mock data.

## Unslop attribution

The UI refinement follows the Unslop design guidance by Damir Sokolovsky, licensed under CC BY 4.0:
https://heydamir.design/unslop

## Development

The repository targets Node.js 22. The existing package script is `npm run dev` (Vercel development server). Configure the required Vercel environment variables before testing API-dependent flows.


## UI design system

This repository includes a project-local copy of the [Unslop UI skill](https://github.com/heydamir/unslop) under `.agents/skills/unslop/`, used as design guidance for spacing, neutral surfaces, typography, icon restraint, responsive layout and purposeful motion. The skill is by Damir Sokolovsky and is licensed CC BY 4.0; the original attribution and license notice are retained in the skill file.
