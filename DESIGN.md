# DESIGN.md

Direction chosen by the owner (Wan Najmi), transcribed here.

- Feel: riso print. Like a two-colour risograph poster: warm paper, riso blue as the main colour, riso orange for the key moments, with solid colour blocks. Toned down after the owner found the full-strength cobalt and fluoro too bright. (Replaced the first "editorial / print" direction, which the owner found too boring and gloomy.)
- Theme: light and dark, with a toggle on the site. (The first riso pass was light only and too bright; the owner asked for calmer colours and a toggle.)
- Logo: the name set as text. No photo, no mark.
- Client work: clients named with role and stack as in the resume. No screenshots, no code. Internal tools anonymized.
- Contact: email shown, phone number not shown.

Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

## Decisions and reasons (R-31)

- Palette, light: warm paper `#F5F0E6`, ink `#1C1E24`, riso blue `#34509E`, riso orange `#E2714B`. Blue and orange are the two riso inks, toned down from full strength so the page is calm to read. Orange never carries text; text on blue is paper (6.6:1).
- Palette, dark: deep blue paper `#141925`, cream ink `#ECE6DA`, light blue headings `#A9B8F2`, orange `#F08A63`. A night version of the same print rather than plain black, so it stays warm instead of gloomy.
- Toggle: a plain outlined text button in the masthead. It follows the system setting until the visitor picks, then remembers the pick in localStorage. Hidden if JavaScript does not run, so it is never a dead control.
- Colour blocks: the opening and the contact are full-bleed blue. The projects sit on an orange tint (`#F3D6C4` light, `#432A22` dark) rather than full-strength orange. Work, toolkit and education stay on paper because they are the reading parts.
- Misregistration motif: the name is printed twice, cream over an orange copy shifted slightly down and right, the way a riso's second ink lands a little off. The same offset returns under the contact email and behind the project numbers. Client names are set in the blue ink instead of highlighted (the owner found the highlighter odd).
- Typeface: Newsreader only, self-hosted, now at heavy weights for display. One family keeps it readable; weight and size carry the poster energy.
- Layout: dates still hang in a left margin column. The Cloone ledger runs in two columns on wide screens so the longest section reads faster, the projects sit side by side as a row, and the toolkit is a two-column index, so sections change shape as you scroll.
- No cards, shadows (other than the print offset), radius or glass.
- Motion: hover and focus states only.
