# Statický archiv PhoenixRise

- Tento repozitář obsahuje statický export WordPressu pro `https://archiv.phoenixrise.cz/`; publikovaný obsah je v `public/`.
- Veřejné URL mají koncové lomítko. Stránky jsou uloženy jako `cesta.html`; koncová lomítka veřejných URL zajišťuje Workers nastavením `assets.html_handling: "force-trailing-slash"`. Kořenová stránka zůstává `index.html`.
- Export obsahuje 1 002 obsahových HTML stránek: hlavní index, 749 článků, 99 datových archivů, 78 kategorií a jejich stránek, 74 stránek výpisu a jeden autorský archiv. Všech 749 canonical odkazů článků končí lomítkem. Sitemap obsahuje 1 002 URL; před jejich kontrolou je nutné oříznout bílé znaky v elementech `loc`.
- Publikovat přímo `public/`, bez buildu. Mapování veřejných URL na HTML soubory zajišťuje Workers podle `wrangler.jsonc`.
- `public/_headers` nastavuje výchozí `Cache-Control: public, max-age=3600` (1 hodina). Pro `/wp-content/*`, `/wp-includes/*` a `/static-archive-modifier.js` jej přepisuje na `public, max-age=86400` (24 hodin). Pravidla nepoužívají `immutable`.
- `public/404.html` obsahuje chybovou stránku s českým vysvětlením, odkazem na úvodní stránku a stylem odvozeným z Firebase. Workers jej používá při nastavení `assets.not_found_handling: "404-page"`. Adresář `public/404/` obsahuje běžný článek, nikoli chybovou stránku.
- `public/static-archive-modifier.js` odstraňuje některé neplatné odkazy na komentáře z HTML za běhu. Nález historických URL `/komentar/` proto není automaticky regresí migrace.
- Repozitář neobsahuje Firebase konfiguraci ani deployment workflow. Stav vzdálených workflow a běžících úloh se spravuje samostatně na GitHubu.
- Současný stav a doporučené nasazení na Workers Static Assets popisuje [docs/deployment.md](docs/deployment.md). Deployment konfiguruje `wrangler.jsonc`: Worker `archiv-phoenixrise-cz`, assets `./public`, `force-trailing-slash`, `404-page`. Produkční nasazení používá `npx wrangler deploy`, preview `npx wrangler preview` s kořenovým blokem `"previews": {}`; připojení GitHubu a domény se nastavuje samostatně.
