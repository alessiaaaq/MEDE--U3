# MEDE · U3 — Climă sau structura culturilor? (județ × an)

Autor: Bădana Alessia · Curs MEDE · Întrebarea: regiunile din România (județe) se aseamănă mai mult după climă sau după structura culturilor?

## Cum se rulează
1. Deschide pe rând `notebooks/MEDE_U3_CP2.ipynb`, apoi `MEDE_U3_CP3.ipynb` și `MEDE_U3_CP4.ipynb` în Google Colab (CP3 și CP4 citesc `results/CP2_matricea_X.csv`).
2. Rulează celulele de sus în jos (Runtime → Run all). Datele se descarcă singure (INS TEMPO prin R `TEMPO`; clima prin NASA POWER) și se salvează în `MyDrive/MEDE_U3`.
3. Parametri: `AN_MIN`, `AN_MAX`, `TEST_DE_LA` (split temporal), `SEED`, `METODA_CLIMA`.

## Structura repo-ului
- `notebooks/` — `CP1_U3.ipynb`, `MEDE_U3_CP2.ipynb`, `MEDE_U3_CP3.ipynb`, `MEDE_U3_CP4.ipynb`
- `datacards/` — `datacard_agricultura_CP2.md`, `datacard_clima_CP2.md` (+ `datacard_U3_CP1.md`)
- `results/` — tabele CSV generate de notebook (matricea X, acoperire, PCA, metrici CP3, clustering/anomalii CP4)
- `figures/` — figurile pentru slide-uri
- `SOA_U3_10_articole.csv` — tabelul SOA (10 articole)

## Etape
- CP2: matricea X (n × d), analiză univariată/bivariată, PCA (scree, loadings), split temporal.
- CP3: PCA baseline vs. UMAP/Isomap, pe fiecare sursă și combinat; trustworthiness, reconstrucție; stabilitate pe seed-uri și subperioade; CCA.
- CP4: clustering (k-means) și anomalii (Isolation Forest) în spațiul redus; silhouette, stabilitate bootstrap; ce apare doar din combinare.

## Limitări
Clima este la reședința județului (proxy). Lipsă în INS tratată ca 0 ha doar pentru ponderi. Rezultatele depind de split-ul temporal ales.