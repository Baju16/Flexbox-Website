# Tropical Paradise

Responsywna strona fikcyjnego biura podróży, którą zrobiłem, przerabiając kurs z MMC School. Głównym celem było przećwiczenie Flexboxa i SCSS.

**Demo:** https://baju16.github.io/Flexbox-Website/

## Co jest na stronie

- wysuwane menu typu hamburger; ikona zmienia kolor na ciemny, gdy przewiniesz do jasnej sekcji
- karty wysp, które po najechaniu obracają się w 3D i pokazują szczegóły
- sekcja ofert, slider z opiniami (Slick Carousel) i formularz kontaktowy
- osobne zdjęcia w tle dla telefonu i desktopu

## Technologie

HTML, SCSS (BEM, partiale, mixiny), JavaScript, jQuery + Slick Carousel, Font Awesome, Google Fonts.

## Uruchomienie

Wystarczy sklonować repo i otworzyć `index.html` w przeglądarce. Style są pisane w `scss/style.scss` i kompilowane do `scss/style.css`, np.:

```bash
sass --watch scss/style.scss scss/style.css
```
