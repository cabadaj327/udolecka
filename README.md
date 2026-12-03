# Pivnice U Dolečka

Webové stránky pivnice U Dolečka, Uherské Hradiště.

Jde o jednostránkový statický web v jediném souboru `index.html` (HTML, CSS a JavaScript dohromady, bez build kroku).

## Nasazení

Web se publikuje přes GitHub Pages. Po každé změně souboru `index.html` ve větvi `claude/shift-planning-app-i32hfr` se spustí workflow `.github/workflows/deploy-pages.yml` a stránku nasadí.

Adresa: https://cabadaj327.github.io/udolecka/

## Úpravy

- Texty, ceny a otevírací doba jsou přímo v `index.html`.
- Fotky v galerii jsou zatím odkazy na obrázky ze stávajícího webu udolecka.cz. Pokud se ten web zruší nebo přestěhuje, je potřeba fotky nahrát do tohoto repozitáře a změnit odkazy.
- Aplikace pro plánování směn, která tu dříve byla, je zachována jen v historii commitů.
