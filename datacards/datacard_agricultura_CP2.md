# Data card — Agricultură (INS TEMPO AGR108A) · versiunea CP2

- Sursă: INS TEMPO-Online, tabel **AGR108A** (suprafața cultivată cu principalele culturi, pe județe, ani). NU Eurostat `apro_cpnhr` (acela este NUTS2; a fost înlocuit).
- Perioadă folosită: 1990–2025, anual. Unitate: hectare (ha). Forma de proprietate: Total.
- Culturi selectate (13): Grau comun, Porumb boabe, Floarea soarelui, Orz, Ovaz, Secara, Rapita, Soia boabe, Cartofi timpurii semitimpurii si de vara, Fasole boabe, Mazare boabe, Sfecla de zahar, Orez
- Rânduri în pivotul județ × an: 1497; celule lipsă: 16.8%.
- Descărcare: pachetul R `TEMPO` (funcția `tempo_bulk`), în Google Colab; fișierul `AGR108A.csv` se regenerează din notebook.
- București: două etichete istorice („Municipiul Bucuresti”, „Mun. Bucuresti -incl. SAI”) unite în `Bucuresti`.
- Valorile lipsă NU sunt completate cu zero în date; la calculul ponderilor lipsă → 0 ha (ipoteză declarată; INS nu raportează suprafețe foarte mici).
- Licență / reutilizare: de verificat termenii INS pentru reutilizare și atribuire înainte de redistribuirea datelor brute.
- Limitări: statistică administrativă (declarată), nu măsurătoare; schimbări de metodologie între ani posibile.