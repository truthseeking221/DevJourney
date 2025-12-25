# Level 11 - GSAP + Lenis: Scroll Experience

## Muc tieu
- Scroll khong chi muot ma con "ke chuyen": reveal, parallax, section-driven.

## Tech
- React + TypeScript + GSAP + Lenis.

## Noi dung
- Dung Lenis cho scroll, GSAP cho motion:
  - Dung `lenis.on('scroll')` de sync scroll voi timeline GSAP (progress 0-1).
- Section reveal: khi scroll den, animate tu opacity 0 -> 1, translate Y.
- Parallax nhe:
  - Hero background / illustration di chuyen cham hon foreground.

## Project
- DevJourney v7:
  - Home tro thanh 1 mini "scroll story":
    - Hero -> Learn -> Projects -> Log.
  - Moi section xuat hien muot, co narrative.
