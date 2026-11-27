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

## Postup a hlavní zjištění
Pro analýzu jsem využila datové tabulky připravené v předchozím SQL projektu. Pro přehlednost jsem zvolila hlavně pruhové a spojnicové grafy, aby byl na první pohled vidět jak vývoj v čase, tak srovnání mezi jednotlivými odvětvími, potravinami a státy.

- **Mzdy a kupní síla:** Průměrná mzda v ČR v letech 2006–2018 postupně rostla napříč všemi odvětvími. Díky výpočtu kupní síly je v tabulce hned vidět, kolik kilogramů či litrů konkrétní potraviny si lidé mohli za průměrnou mzdu dovolit.
- **Srovnání Evropy:** V evropském srovnání je patrný výrazný rozdíl v průměrném HDP mezi největšími ekonomikami a menšími státy, přičemž u většiny zemí je vidět dlouhodobý růst.
