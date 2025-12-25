# Level 10 - Lenis: Smooth Scroll chuan

## Muc tieu
- Tao trai nghiem scroll muot & controllable.

## Tech
- React + TypeScript + Lenis.

## Tai lieu
- Lenis GitHub & docs.

## Noi dung
### Lenis basics
- Tao instance `new Lenis({ smoothWheel: true, ... })`.
- `lenis.raf(time)` + `requestAnimationFrame`.
- `lenis.on('scroll', callback)` lay scroll, limit, velocity.

### Tich hop
- Viet hook `useLenis` de dung o App.
- Dam bao khong xung dot voi CSS `scroll-behavior`.

## Project
- DevJourney v6:
  - Toan site dung Lenis smooth scroll.
  - Kiem tra behavior tren desktop & mobile.
