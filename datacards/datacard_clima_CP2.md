# Data card — Climă · versiunea CP2

- Sursă efectivă: **NASA POWER (MERRA-2), T2M + PRECTOTCORR, zilnic**.
- Perioadă: 1990–2025. Rezoluție temporală de intrare: zilnică; agregare: anuală și pe sezonul de vegetație (apr–sep).
- Rezoluție spațială: punct la coordonatele reședinței de județ (proxy). NU este media pe suprafața județului.
- Variabile derivate: T_an (°C), P_an (mm), T_veg (°C), P_veg (mm).
- Rânduri județ–an: 1512 din 1512 posibile; valori lipsă: {'T_an': 0, 'P_an': 0, 'T_veg': 0, 'P_veg': 0}.
- Schimbare față de CP0/CP1: ERA5-Land prin Open-Meteo nu a returnat precipitații zilnice și a atins limitele API (HTTP 429); sursa a fost înlocuită pentru a avea ambele variabile complete. Se declară ca limitare.
- Licență / atribuire: de verificat termenii sursei (NASA POWER / Open-Meteo / Copernicus) înainte de redistribuire.
- Limitări: puncte, nu medii pe județ; rezoluție grosieră (~0,25–0,5°); reanaliză, nu măsurători de stație.