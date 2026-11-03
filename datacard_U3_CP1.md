# MEDE U3 — Data Card
## Proiect: Climă și structura culturilor pe județe și ani

### Întrebarea de cercetare
Regiunile se aseamănă după climă sau după structura culturilor?

### Unitatea de analiză
Județ × an. Agregarea datelor climatice la nivel de județ
trebuie documentată și verificată înainte de analiză.

### Sursa 1 — Climă
- Dataset: ERA5-Land monthly averaged data
- Furnizor: Copernicus Climate Change Service / ECMWF
- Acoperire temporală disponibilă: din 1950 până în prezent
- Rezoluție temporală a produsului: lunară
- Grilă publicată în CDS: 0,1° × 0,1°
- Variabile vizate: temperatura la 2 m și precipitațiile
- Licență: CC BY 4.0
- DOI: 10.24381/cds.68d2bb30
- Portal: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-monthly-means
- Perioada efectiv descărcată: DE COMPLETAT
- Unități și transformări efective: DE VERIFICAT din fișierul descărcat
- Valori lipsă și acoperire pe județe: DE CALCULAT

### Sursa 2 — Agricultură
- Sursă propusă: INS TEMPO-Online
- Tabelul statistic exact: DE IDENTIFICAT
- Indicatori și culturi: DE SELECTAT
- Unitate de măsură: DE VERIFICAT în tabelul oficial
- Perioada disponibilă și perioada selectată: DE VERIFICAT
- Goluri de date: DE CALCULAT
- Licență / condiții de reutilizare: DE VERIFICAT

### Limitări și decizii metodologice
- Nu se completează golurile cu valori inventate.
- Perioada comună se alege după verificarea ambelor surse.
- Temperatura și precipitațiile trebuie transformate în indicatori
  anuali documentați, dacă analiza se face la nivel de an.
- Pentru PCA, variabilele numerice trebuie armonizate și standardizate.
- Nu se raportează rezultate empirice înainte de rularea analizei.

### Reproductibilitate
- Notebook: Google Colab
- Versiune Python și biblioteci: de înregistrat la rulare
- Data descărcării și versiunea fișierelor: DE COMPLETAT
