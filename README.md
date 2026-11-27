# Power BI projekt – Analýza mezd a cen potravin

Tento report navazuje na můj předchozí SQL projekt a zaměřuje se na vývoj průměrných mezd, cen vybraných potravin a kupní síly v České republice v letech 2006–2018, včetně srovnání HDP evropských států.

## Obsah reportu
Report je rozdělen do tří přehledných stránek s navigačními tlačítky a filtry (průřezy):

1. **Mzdy v ČR**
   - Celková průměrná mzda za sledované období (karta).
   - Vývoj průměrné mzdy v čase (spojnicový graf).
   - Srovnání průměrných mezd podle jednotlivých odvětví (pruhový graf).
   - Možnost filtrování podle konkrétního roku.

2. **Potraviny a kupní síla**
   - Přehled průměrných cen vybraných potravin (pruhový graf).
   - Detailní tabulka s průměrnou cenou a vypočtenou kupní silou (kolik kg nebo kusů dané potraviny lze koupit za průměrnou mzdu).
   - Možnost filtrování podle konkrétní potraviny.

3. **Evropa**
   - Srovnání průměrného HDP evropských států (pruhový graf).
   - Vývoj průměrného HDP v čase (spojnicový graf).
   - Možnost filtrování podle státu.

## Použité prvky v Power BI
- Propojení dvou datových tabulek přes sloupec s rokem (`date_year`).
- Vytvoření vlastní míry (`Prumerna_mzda`) pro výpočet průměrné mzdy.
- Vytvoření vypočteného sloupce (`Kupni_sila`) pro zjištění kupní síly.
- Využití průřezů (slicerů) a navigačních tlačítek mezi stránkami.
