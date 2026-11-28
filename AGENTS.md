# Statický archiv PhoenixRise

- Tento repozitář obsahuje statický export WordPressu pro `https://archiv.phoenixrise.cz/`; publikovaný obsah je v `public/`.
- Veřejné URL mají koncové lomítko. Stránky jsou uloženy jako `cesta/index.html`, aby stejné URL fungovaly i na statickém hostingu.
- Export obsahuje 1 002 obsahových HTML stránek: hlavní index, 749 článků, 99 datových archivů, 78 kategorií a jejich stránek, 74 stránek výpisu a jeden autorský archiv. Všech 749 canonical odkazů článků končí lomítkem. Sitemap obsahuje 1 002 URL; před jejich kontrolou je nutné oříznout bílé znaky v elementech `loc`.
- Publikovat přímo `public/`, bez buildu. `scripts/migrate-html-paths.py` je jednorázový nástroj pro převod `cesta.html` na `cesta/index.html`, nikoli build krok. Podporuje `--dry-run`, kontroluje kolize a při opakovaném spuštění nic nemění. Kořenový `404.html` a všechny `index.html` vynechává.
- `public/404.html` obsahuje chybovou stránku s českým vysvětlením, odkazem na úvodní stránku a stylem odvozeným z Firebase. Workers jej používá při nastavení `assets.not_found_handling: "404-page"`. Adresář `public/404/` obsahuje běžný článek, nikoli chybovou stránku.
- `public/static-archive-modifier.js` odstraňuje některé neplatné odkazy na komentáře z HTML za běhu. Nález historických URL `/komentar/` proto není automaticky regresí migrace.
- Tato větev neobsahuje Firebase konfiguraci ani deployment workflow. Lokální odstranění workflow nevypíná workflow na GitHubu v jiných větvích ani běžící úlohy.
- Současný stav a doporučené nasazení na Workers Static Assets popisuje [docs/deployment.md](docs/deployment.md). Deployment konfiguruje `wrangler.jsonc`: Worker `archiv-phoenixrise-cz`, assets `./public`, `force-trailing-slash`, `404-page`. Produkční nasazení používá `npx wrangler deploy`, preview `npx wrangler preview` s kořenovým blokem `"previews": {}`; připojení GitHubu a domény se nastavuje samostatně.
