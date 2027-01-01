# SOI

**Generated** : 2027-01-01T01:13:15.358524+00:00  
**Couverture** : bulletin complet  
**Santé technique** : 6/10 — **Rating** : Unknown  
_(score = santé technique durable ; le rating = tradabilité/EV. Timing d'entrée distinct ci-dessous — audit §A3.)_  
**Subtitle** : indeterminate · volatilite normal · €111.20  

> ❄️ **EVENT-FROZEN** — horizon gelé jusqu'au 2027-01-08 — US Employment Situation (NFP / unemployment / earnings) (J-5 sess · macro taux)  
> ↳ spot €111.20 (+1.4% vs entrée) · entrée €109.63 · stop €103.61 · T1 €117.87 · R/R 1.37  
> ↳ ¼-Kelly 0.036 · _first-passage empirique daily (historique réel, n≈217) · non recalibrée track-record (n=0)_  

> ⚠ **QA flags (1, dont 0 high)** — champs SUSPECTS (la section data fraîche prime) :
>   - **[MEDIUM]** §04 Pitchfork — Position dans le canal 151 % hors [0,100] (R² max 0.77). Canal dégénéré (bornes possiblement sous le prix) — à ne pas interpréter.


## Régime & alignement multi-TF

- **Daily** : range (trend-range)  
- **H4** : range | **H1** : range  
- **Flag multi-TF** : mixed (score 3)


## Lecture chartiste

Plan privilegie B (swing), composite 6/10, conviction 'Unknown'.


## Plans d'achat — Swing / Deep (methode v4)

_Cloture 2026-12-30 : 111.2 · ATR Wilder 6.58 (5.91 %)_
- **Swing** : plage **101.77 → 96.63** (-8.48 % a -13.1 % sous la cloture, 0.78 ATR) — touchee 50 % → 30 % du temps en 10 seances ; supports reels dans la plage : 101.5-104.75 (A) ; 97.95-100.75 (A). stop INDICATIF 89.66 (-7.21 % sous le bas ; sous le support 92.95-96.02 (- 0,5 ATR)).
- **Deep** : plage **96.63 → 75.64** (-13.1 % a -31.98 % sous la cloture, 3.19 ATR) — touchee 50 % → 15 % du temps en 20 seances ; supports reels dans la plage : 92.95-96.02 (B) ; 89.15-91.65 (B) ; 85.75-88.9 (A) ; 81.6-84.75 (A) ; 77.85-80.05 (B). stop INDICATIF 69.26 (-8.43 % sous le bas ; sous le support 72.55-72.9 (- 0,5 ATR)).
- ACHAT PAS CHER : inactif (1.22 ATR sous le plus haut 20 s., RSI(2) 82.1 ; seuils 4,7 ATR, ou RSI(2) < 10 et 3 ATR).
- Supports reels sous le cours (pour le Warden) : 104.8-107.8 (B, -3.06 %) ; 101.5-104.75 (A, -5.8 %) ; 97.95-100.75 (A, -9.4 %) ; 92.95-96.02 (B, -13.65 %) ; 89.15-91.65 (B, -17.58 %) ; 85.75-88.9 (A, -20.05 %)
- Resistances reelles au-dessus : 114.1-117.0 (A, 2.61 %) ; 117.4-120.25 (A, 5.58 %) ; 121.8-123.3 (B, 9.53 %) ; 125.2-128.0 (A, 12.59 %)
- _Swing et Deep sont des PLAGES d'achat contigues (decote croissante) : il n'y a pas de point optimal, la profondeur fait l'avantage (rejeu 2001-2026), pas l'emplacement exact d'un niveau ; le stop est INDICATIF, le Warden decide ; le signal ACHAT PAS CHER est le seul avantage prouve contre un achat au hasard._


## Risque mesuré — ce qui borne (et ce qui ne borne pas) la perte

- 🔴 **Régime de gap : gap_prone** — p_breach(-3 %)=4.77 % >= 3 % — franchissements FREQUENTS ; la reponse est une TAILLE plus faible, pas un stop plus large
- **Au stop du plan (6.83 %)** : le gap seul le franchit 0.626 % des séances (8 fois sur 1278).
   - exécution **2.468 pt plus bas** dans le cas TYPIQUE (médiane), 15.062 au p90, **22.464 au pire**
   - perte réelle **13.306 %** en moyenne _(tirée par la queue)_, jusqu'à **29.294 %** — au lieu des 6.83 % annoncés par la distance
   - coût AMORTI sur toutes les séances : 0.0405 % _(ce que le gap coûte en moyenne, pas ce qu'il coûte le jour où il frappe)_
   - ⚠ seulement 8 franchissement(s) observé(s) : montants indicatifs, pas des espérances fiables. La médiane résiste mieux que la moyenne à un si petit nombre.
  - ⚠ **Sur un titre gap-prone, la réponse est une TAILLE plus faible, PAS un stop plus large** : élargir échange de la fréquence contre de la sévérité (T1). Ne jamais proposer d'élargir un stop en invoquant le gap.
- Chocs d'ouverture : p05 -2.925 % | p01 -5.697 % | pire -29.294 % _(sur 1278 séances)_
- **P(stop avant cible)** _(source : daily, 1279 séances — à préférer au 5 s sur swing et deep, où celui-ci ne dispose que d'une trentaine d'observations effectives)_ :
   - intraday : **0.4217** [0.3499 ; 0.4961] _(largeur 14.6 pt, n_eff 173.1)_
   - swing : **0.4828** [0.4305 ; 0.5354] _(largeur 10.5 pt, n_eff 345.8)_
   - deep : **0.4313** [0.3799 ; 0.4839] _(largeur 10.4 pt, n_eff 345.8)_
- **VaR/CVaR à 1 j (fenêtre adaptative, 420 séances)** : VaR **-7.72 %** | CVaR **-13.46 %** | vol 5.95 %/j
   - _fenêtre arrêtée : rupture de regime a 480 seances en arriere (volatilite 3.09 % contre 6.07 % aujourd'hui, rapport 0.51)_
   - _C'est CETTE fenêtre qu'il faut utiliser pour dimensionner : ni l'année civile (arbitraire) ni l'historique complet (qui mélange des régimes sans rapport)._
- 5 jours **mesuré** : VaR -13.29 % vs -12.44 % si l'on extrapolait par √5 _(rapport 1.068 ; < 1 = le √5 surestime)_
- **β de baisse : 1.0998** (β de hausse 1.5733, asymétrie 0.6991) vs FCHI — 620 séances de repli, historique complet
   - ⚠ le β de baisse récent vaut 0.199× celui de l'historique complet : la sensibilité du titre au marché a changé.


## Echelle Warden — OU poser le stop

- **Verdict : AUCUN couple (stop, cible) ne tient les contraintes. Ce n'est pas un defaut du calcul : la structure est trop loin sous le spot pour qu'un stop structurel soit rentable a ces cibles. Le levier de fond n'est PAS la distance du stop mais la TAILLE de la ligne — voir `min_target_for_rr` pour savoir a partir de quelle cible chaque stop redeviendrait defendable. **MAIS ON POSE QUAND MEME** : `best_effort` porte le moins mauvais couple, non conforme et marque comme tel. Laisser la ligne NUE est pire — rien n'y coupe la baisse avant la perte du notionnel investi ; un stop ne borne pas la perte (un gap l'execute sous son seuil), il la limite en esperance.**
- **Couple retenu** : stop 103.6931 sur grid_snapped (0.95 ATR, 6.751 %) — p(stop avant cible) 0.5988 [0.55 ; 0.65], R/R 2.975, perte reelle 7.097 % (gap inclus), CVaR 10.654 %, EV 1.0167 % — **NON CONFORME (best_effort — proposition de derniere main)**
   - severite des violations : 0.1891 (somme des depassements RELATIFS a chaque seuil ; c'est elle qui a departage, l'esperance ne tranchant qu'a severites egales)
   - viole : p_stop_first 0.599, borne haute 0.649 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
   - viole : R/R 2.98 < plancher 3.00 (mesure vs SPOT, gap inclus)
- Budget de queue : **12.0 %** du notionnel — ⚠ VALEUR FIGEE (valeur de repli (ligne absente de l'allocation)), PAS une mesure. L'allocation derivee de la contrainte du compte n'etait pas disponible.
- Candidats (la structure propose, la statistique elimine) :
   - ⚪ sr_based a 0.57 ATR (stop 5.581 %) — p(stop avant cible) 0.652 [0.60 ; 0.70], R/R 3.534, perte reelle 5.975 % (gap inclus), EV 0.9281 % — **REFUSE**
      - refuse : p_stop_first 0.652, borne haute 0.701 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
   - 🔴 support a 0.95 ATR (stop 7.601 %) — p(stop avant cible) 0.5657 [0.51 ; 0.62], R/R 2.665, perte reelle 7.924 % (gap inclus), EV 0.7718 % — **REFUSE**
      - refuse : p_stop_first 0.566, borne haute 0.617 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.66 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - ⚠ support DETECTE a 0.47 ATR du spot — compartiment <1, mesure a 45.2 % de casse (IC clusterise [0.416 ; 0.486] sur 1171 touches, registre point-in-time). C'est un pile ou face : l'ancrage n'apporte rien de plus qu'une distance arbitraire et rapproche le stop du bruit. Si c'est le seul disponible, la ligne n'est pas ancrable et le levier redevient la TAILLE.
   - ⚪ swing_based a 1.27 ATR (stop 9.359 %) — p(stop avant cible) 0.5119 [0.46 ; 0.56], R/R 2.188, perte reelle 9.65 % (gap inclus), EV 0.6297 % — **REFUSE**
      - refuse : p_stop_first 0.512, borne haute 0.564 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.19 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 12.25 % > budget 12.00 %
   - 🟢 support a 2.18 ATR (stop 14.274 %) — p(stop avant cible) 0.3495 [0.30 ; 0.40], R/R 1.438, perte reelle 14.684 % (gap inclus), EV 0.2119 % — **REFUSE**
      - refuse : R/R 1.44 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 17.02 % > budget 12.00 %
   - 🟢 support a 4.9 ATR (stop 29.04 %) — p(stop avant cible) 0.0384 [0.02 ; 0.06], R/R 0.724, perte reelle 29.175 % (gap inclus), EV 1.3105 % — **REFUSE**
      - refuse : R/R 0.72 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 28.22 % > budget 12.00 %
   - ⚪ atr_grid a 0.25 ATR (stop 1.354 %) — p(stop avant cible) 0.8972 [0.86 ; 0.93], R/R 14.633, perte reelle 1.443 % (gap inclus), EV 0.4066 % — **REFUSE**
      - refuse : cible atteinte seulement 6.0 % du temps (< 15 %) meme a 10 seances : le R/R de 14.63 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.897, borne haute 0.926 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
   - ⚪ grid_snapped a 0.57 ATR (stop 4.731 %) — p(stop avant cible) 0.7023 [0.65 ; 0.75], R/R 4.206, perte reelle 5.021 % (gap inclus), EV 0.9334 % — **REFUSE**
      - refuse : p_stop_first 0.702, borne haute 0.749 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
   - 🔴 grid_snapped a 0.95 ATR (stop 6.751 %) — p(stop avant cible) 0.5988 [0.55 ; 0.65], R/R 2.975, perte reelle 7.097 % (gap inclus), EV 1.0167 % — **REFUSE**
      - refuse : p_stop_first 0.599, borne haute 0.649 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.98 < plancher 3.00 (mesure vs SPOT, gap inclus)
   - ⚪ grid_snapped a 1.27 ATR (stop 8.509 %) — p(stop avant cible) 0.5437 [0.49 ; 0.60], R/R 2.397, perte reelle 8.808 % (gap inclus), EV 0.5168 % — **REFUSE**
      - refuse : p_stop_first 0.544, borne haute 0.596 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.40 < plancher 3.00 (mesure vs SPOT, gap inclus)
   - 🟢 grid_snapped a 2.18 ATR (stop 13.423 %) — p(stop avant cible) 0.3706 [0.32 ; 0.42], R/R 1.526, perte reelle 13.836 % (gap inclus), EV 0.2664 % — **REFUSE**
      - refuse : R/R 1.53 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.48 % > budget 12.00 %
   - ⚪ atr_grid a 3.0 ATR (stop 16.249 %) — p(stop avant cible) 0.2832 [0.24 ; 0.33], R/R 1.278, perte reelle 16.524 % (gap inclus), EV 0.7363 % — **REFUSE**
      - refuse : R/R 1.28 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 17.81 % > budget 12.00 %
   - ⚪ atr_grid a 3.5 ATR (stop 18.957 %) — p(stop avant cible) 0.2106 [0.17 ; 0.26], R/R 1.093, perte reelle 19.327 % (gap inclus), EV 1.0821 % — **REFUSE**
      - refuse : R/R 1.09 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 20.52 % > budget 12.00 %
   - ⚪ atr_grid a 4.0 ATR (stop 21.665 %) — p(stop avant cible) 0.1447 [0.11 ; 0.18], R/R 0.963, perte reelle 21.937 % (gap inclus), EV 1.2296 % — **REFUSE**
      - refuse : R/R 0.96 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 22.45 % > budget 12.00 %
   - ⚪ atr_grid a 4.5 ATR (stop 24.373 %) — p(stop avant cible) 0.1023 [0.07 ; 0.14], R/R 0.859, perte reelle 24.579 % (gap inclus), EV 1.1967 % — **REFUSE**
      - refuse : R/R 0.86 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 24.79 % > budget 12.00 %
   - 🟢 grid_snapped a 4.9 ATR (stop 28.19 %) — p(stop avant cible) 0.0463 [0.03 ; 0.07], R/R 0.745, perte reelle 28.353 % (gap inclus), EV 1.2911 % — **REFUSE**
      - refuse : R/R 0.74 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 28.16 % > budget 12.00 %
   - ⚪ atr_grid a 5.5 ATR (stop 29.789 %) — p(stop avant cible) 0.0244 [0.01 ; 0.04], R/R 0.705, perte reelle 29.931 % (gap inclus), EV 1.3915 % — **REFUSE**
      - refuse : R/R 0.71 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 27.46 % > budget 12.00 %
   - ⚪ atr_grid a 6.0 ATR (stop 32.497 %) — p(stop avant cible) 0.02 [0.01 ; 0.04], R/R 0.648, perte reelle 32.566 % (gap inclus), EV 1.3368 % — **REFUSE**
      - refuse : R/R 0.65 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 28.54 % > budget 12.00 %
   - ⚪ atr_grid a 6.5 ATR (stop 35.206 %) — p(stop avant cible) 0.016 [0.01 ; 0.03], R/R 0.6, perte reelle 35.206 % (gap inclus), EV 1.3265 % — **REFUSE**
      - refuse : R/R 0.60 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 28.76 % > budget 12.00 %
   - ⚪ atr_grid a 7.0 ATR (stop 37.914 %) — p(stop avant cible) 0.0095 [0.00 ; 0.02], R/R 0.556, perte reelle 38.005 % (gap inclus), EV 1.3384 % — **REFUSE**
      - refuse : R/R 0.56 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 28.51 % > budget 12.00 %
   - ⚪ atr_grid a 7.5 ATR (stop 40.622 %) — p(stop avant cible) 0.0012 [0.00 ; 0.01], R/R 0.52, perte reelle 40.622 % (gap inclus), EV 1.3746 % — **REFUSE**
      - refuse : R/R 0.52 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 27.76 % > budget 12.00 %
   - ⚪ atr_grid a 8.0 ATR (stop 43.33 %) — p(stop avant cible) 0.0 [0.00 ; 0.01], R/R 0.487, perte reelle 43.33 % (gap inclus), EV 1.3851 % — **REFUSE**
      - refuse : R/R 0.49 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 27.57 % > budget 12.00 %
- ⚠ **Un ancrage marque `faible` est un support DETECTE a moins de 1 ATR du spot : mesure a 51 % de casse (pile ou face, IC clusterise [0,474 ; 0,545]) contre ~35 % au-dela. Il est GARDE comme candidat, jamais refuse en silence — mais si c est le seul disponible, la ligne n est pas ancrable et le levier redevient la TAILLE.**
- ⚠ `anchor_quality: non mesure` ne veut PAS dire mauvais : la mesure porte sur les supports DETECTES, pas sur un multiple d ATR ni sur un bas de canal.


## Distances ATR x horizon — p(touche) a 1 / 5 / 20 seances

- Reference : spot 111.2, ATR14 6.0229 (5.416 % du cours). **Les prix ci-dessous sont ancres sur ce spot de cloture : les REANCRER sur le prix vivant avant de poser.**
- **Horizon = consigne operateur.** intraday -> 1 seance ; SANS PRECISION -> swing, 5 seances ; positionnel/long -> 20.
- **Bornes appliquees d'office par le calculateur** : aucune tranche touchee plus de **45.0 %** du temps a l'horizon retenu ; aucune sous le **bruit journalier** du titre (0.348 ATR = 1.885 % du cours, soit l'excursion adverse mediane d'une seance) ; deux tranches jamais separees par moins que ce bruit. Ce sont des DEFAUTS DU MODULE : ils cedent avant toute consigne, et le rapport le dit.

| distance | % du cours | prix (spot ref) | p(touche) 1s | p(touche) 2s | p(touche) 3s | p(touche) 5s | p(touche) 10s | p(touche) 20s |
|---|---|---|---|---|---|---|---|---|
| 0.05 ATR | 0.271 % | 110.8989 | 91.16 % | 94.2 % | 95.47 % | 96.55 % | 97.72 % | 98.7 % |
| 0.1 ATR | 0.542 % | 110.5977 | 84.38 % | 89.87 % | 91.83 % | 94.28 % | 96.04 % | 97.2 % |
| 0.15 ATR | 0.812 % | 110.2966 | 77.01 % | 84.56 % | 87.2 % | 90.43 % | 93.26 % | 94.99 % |
| 0.2 ATR | 1.083 % | 109.9954 | 68.17 % | 79.35 % | 83.17 % | 87.48 % | 91.08 % | 93.19 % |
| 0.25 ATR | 1.354 % | 109.6943 | 61.98 % | 75.52 % | 79.72 % | 85.8 % | 89.69 % | 92.69 % |
| 0.35 ATR | 1.896 % | 109.092 | 49.8 % | 66.57 % | 72.64 % | 80.67 % | 85.43 % | 90.09 % |
| 0.5 ATR | 2.708 % | 108.1886 | 35.95 % | 55.06 % | 62.4 % | 73.08 % | 80.97 % | 87.29 % |
| 0.75 ATR | 4.062 % | 106.6829 | 16.9 % | 35.0 % | 46.06 % | 57.99 % | 72.25 % | 80.68 % |
| 1.0 ATR | 5.416 % | 105.1771 | 8.06 % | 23.3 % | 33.86 % | 46.94 % | 64.52 % | 75.48 % |
| 1.25 ATR | 6.77 % | 103.6714 | 4.03 % | 15.73 % | 25.3 % | 37.48 % | 56.89 % | 70.77 % |
| 1.5 ATR | 8.124 % | 102.1657 | 2.16 % | 10.72 % | 18.41 % | 30.18 % | 49.16 % | 64.66 % |
| 2.0 ATR | 10.832 % | 99.1543 | 0.49 % | 4.42 % | 8.96 % | 18.05 % | 34.89 % | 53.55 % |
| 2.5 ATR | 13.541 % | 96.1429 | 0.29 % | 2.36 % | 4.92 % | 11.64 % | 24.18 % | 45.45 % |
| 3.0 ATR | 16.249 % | 93.1314 | 0.2 % | 0.88 % | 2.66 % | 7.5 % | 17.34 % | 37.84 % |
| 4.0 ATR | 21.665 % | 87.1086 | 0.1 % | 0.59 % | 1.38 % | 3.55 % | 10.31 % | 24.52 % |
| 6.0 ATR | 32.497 % | 75.0629 | 0.0 % | 0.29 % | 0.79 % | 1.58 % | 4.46 % | 12.71 % |

**A quelle distance poser pour n'etre sorti que p % du temps** (lecture INVERSE — c'est elle qui sert a arbitrer) :

| horizon | p=75 % | p=50 % | p=45 % | p=33 % | p=25 % | p=20 % | p=10 % | p=5 % |
|---|---|---|---|---|---|---|---|---|
| **1 s.** | 0.16 ATR | 0.35 ATR | 0.40 ATR | 0.54 ATR | 0.64 ATR | 0.71 ATR | 0.94 ATR | 1.19 ATR |
| **2 s.** | 0.26 ATR | 0.56 ATR | 0.62 ATR | 0.79 ATR | 0.96 ATR | 1.11 ATR | 1.56 ATR | 1.95 ATR |
| **3 s.** | 0.32 ATR | 0.69 ATR | 0.77 ATR | 1.02 ATR | 1.26 ATR | 1.44 ATR | 1.95 ATR | 2.49 ATR |
| **5 s.** | 0.46 ATR | 0.93 ATR | 1.05 ATR | 1.40 ATR | 1.71 ATR | 1.92 ATR | 2.70 ATR | 3.63 ATR |
| **10 s.** | 0.67 ATR | 1.47 ATR | 1.65 ATR | 2.09 ATR | 2.46 ATR | 2.81 ATR | 4.11 ATR | 5.82 ATR |
| **20 s.** | 1.02 ATR | 2.22 ATR | 2.53 ATR | 3.36 ATR | 3.96 ATR | 4.76 ATR | hors grille | hors grille |

**Distance optimale par horizon** (plage utile mesuree, puis meilleur point unique de cette plage) :
- **1 seance(s)** : plage utile VIDE (borne basse 0.402 ATR au-dessus du haut de la grille, 0.25 ATR) _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum — ATR (— %, prix —), p(touche) — % (en stress — %)  ✅ optimum identifie (69.8 % des re-echantillons)
- **2 seance(s)** : plage utile 0.625–0.75 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.75 ATR (4.062 %, prix 106.6831), p(touche) 35.0 % (en stress 82.35 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 26.1 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **3 seance(s)** : plage utile 0.772–1.0 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (5.416 %, prix 105.1774), p(touche) 33.86 % (en stress 86.27 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 31.6 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **5 seance(s)** : plage utile 1.051–1.25 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.25 ATR (6.77 %, prix 103.6718), p(touche) 37.48 % (en stress 90.2 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 30.6 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **10 seance(s)** : plage utile VIDE (borne basse 1.646 ATR au-dessus du haut de la grille, 1.5 ATR) _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum — ATR (— %, prix —), p(touche) — % (en stress — %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 26.9 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **20 seance(s)** : plage utile VIDE (borne basse 2.53 ATR au-dessus du haut de la grille, 2.5 ATR) _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum — ATR (— %, prix —), p(touche) — % (en stress — %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 21.5 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.

- p(touche) = part des fenetres de N seances ou le prix est venu chercher un stop pose a cette distance SOUS le prix d'entree de la fenetre. Mesure sur les barres reelles du titre, pas modelisee.

- **Ce que la mesure permet** : CE QUE LA MESURE PERMET, ET CE QU'ELLE NE PERMET PAS. Un bootstrap par blocs (800 re-echantillons, blocs de 20 seances) demande si l'optimum de croissance survit au re-echantillonnage. Resultat du 26/08 : A 1 SEANCE, NON — sur RHM le vainqueur ne gagne que 45,8 % des re-echantillons, sur MSTR 31,6 %. Il n'existe donc PAS d'arbitrage purement calculatoire de la distance intraday : le rendement ne distingue pas les distances proches. C'est un resultat, pas une lacune — il dit que d'autres criteres (tolerance de sortie via `inverse_by_horizon`, niveau structurel, marge) peuvent trancher SANS RIEN COUTER en rendement mesure. A 5 et 20 seances sur RHM l'optimum EST identifie, et il est au maximum de la grille : le rendement pur veut le stop le plus large, et ce qui l'en empeche est le PORTEFEUILLE (cash rendu, marge), pas la ligne.
- **Comment choisir** : LE CHOIX DE LA DISTANCE EST UN ARBITRAGE, PAS UNE LECTURE. 1) L'horizon vient de la consigne. 2) Fixer une TOLERANCE DE SORTIE — combien de fois sur dix accepte-t-on d'etre stoppe a cet horizon ? 3) Lire `inverse_by_horizon[<H>].p<XX>` : c'est la distance qui realise cette tolerance SUR CE TITRE. 4) Croiser avec la plage utile (`optimal_by_horizon[<H>].range_atr`) et avec `ordinary_pct`, qui dit ce que la distance rapporte. 5) Si `best_is_corner` est vrai, ne PAS citer `best_atr` comme un optimum : l'objectif est monotone, il n'y a pas de point interieur, et c'est la tolerance qui doit trancher. 6) Annoncer la distance retenue AVEC sa p(touche) : c'est le seul chiffre qui permet a l'operateur de contester le choix.


## Edge, scénarios & sizing

- EV/risk : 0.22 | EV/share : €1.325 | p_fill : —
- P(cible avant stop) _(first-passage MC, la proba OCO)_ : T1 48 % | T2 28 % | T3 17 %
- Kelly (position) : f* 0.144 | ¼-Kelly 0.036 _(fraction du capital ; ¼-Kelly recommandé ; Kelly ≤ 0 ⇒ mise optimale nulle ⇒ Pass, même si l'EV blended scale-out reste marginalement positive)_
- Calibration des probas : _first-passage empirique daily (historique réel, n≈217) · non recalibrée track-record (n=0)_
- Régime probabiliste (posterior HMM, swing) : bull 75.5 | bear 19.5 | side 5.0  _(probas d'ÉTAT de régime, bornées [5,85]% ; ≠ Monte-Carlo de l'EV ci-dessus)_
- Sizing : notional réel 334.0 (= 3 part(s) × prix) · cible 400.0


## Microstructure intraday (5 s réel · 125 séances)

- **First-passage & EV RÉELS par horizon** _(vérité terrain 5 s, **pondérés par récence** demi-vie ≈120.0 séances → régime des ~2-3 dernières semaines dominant ; entrée au DIP ; n_eff = échantillon effectif ; à comparer à l'EV GBM — le GBM tend à sur-estimer)_ :
  - **intraday** (entrée dip −0.636% → cible +2.726% / stop −2.5%, p_fill 86%, n_eff≈92.2) : P(cible|rempli) **33%** · **EV/risk -0.210** (×p_fill ; si rempli -0.61% du capital)
  - **swing** (entrée dip −1.414% → cible +7.512% / stop −5.494%, p_fill 82%, n_eff≈96.1) : P(cible|rempli) **39%** · **EV/risk -0.123** (×p_fill ; si rempli -0.82% du capital)
  - **deep** (entrée dip −2.175% → cible +8.358% / stop −8.305%, p_fill 76%, n_eff≈87.6) : P(cible|rempli) **44%** · **EV/risk -0.134** (×p_fill ; si rempli -1.46% du capital)
- Courbe de touche réelle (high atteint, en séance) : +0.5%→83% · +1.0%→74% · +2.0%→62% · +3.0%→46% · +5.0%→29% · +8.0%→10%
- Range intraday médian 7.0% (p90 13.76%) · excursion haute méd. +2.7% / basse méd. −3.24%
- Profil de vol intra : ouverture 4.423% vs midi 1.287% vs clôture 1.954% _(ouverture ~3.4× plus volatile → privilégier/éviter selon le setup)_
- **Asset Behavior Profiler** (160 séances, frais pipeline) : **choppy-dominant (trend-following risqué)** _(jours choppy 85% · range 13% · trend ↑1%/↓1% ; spike-down 73% · recovery-V 34%)_
- **Régime intraday** : **chop** _(efficiency 0.117 ; neutre — autocorr 0.002)_ ; drift intra méd. -0.88% ; recovery-V 29%
- **σ réalisé intraday** 3.81% (sans gap overnight) — le MC l'utilise pour l'horizon intraday (le σ daily, plus élevé, surestimait les touches)
- Opening range (30min) : cassure haut 55% / bas 78% / whipsaw 36%
- POC intraday (dernière séance, temps-au-prix) : 111.4765 (VA 109.8045–114.4025 ; dernier close 111.96)


## 🎣 PRE-OUVERTURE FISHING — playbook début de séance (5 s)

_À appliquer au réveil ~30 min avant l'open US : où poser des limit/trailing buy AVANT l'ouverture (réf. = close de la veille), avec proba de remplissage et de rebond. Vérité terrain 5 s, pondérée récence._
- **▶ Plan recommandé** : achat **−5.0%** sous le close veille · fill 30% · rebond 66% · **stop −6.95%** sous le fill (sous le bruit) · cible +2.1% · R/R 0.3 (high win-rate)
- Gaps overnight (n=159) : méd. 0.56% · baisse 40% (gap-down >1% 26% · >2% 18%)
- Excursion ouverture 5min (n=160) : bas méd −1.01% (p90 −3.1%) · haut méd +0.82% · range méd 2.14%
- Excursion ouverture 15min (n=160) : bas méd −1.4% (p90 −3.34%) · haut méd +1.06% · range méd 2.95%
- Excursion ouverture 30min (n=160) : bas méd −1.56% (p90 −3.74%) · haut méd +1.13% · range méd 3.18%
- Excursion ouverture 60min (n=160) : bas méd −1.76% (p90 −4.51%) · haut méd +1.44% · range méd 3.65%
- **Niveaux d'achat fishing** (limit buy à −L% sous le close veille 111.65 ; rebond = P(prix +1.0% après fill, déclenche un réveil de gestion)) :
   - −0.5% : fill 30min 59% · séance 77% (120/159) · gap 33% · délai 0.2min · rebond 61% (78/120) (MFE +1.63%)
   - −1.0% : fill 30min 55% · séance 73% (114/159) · gap 26% · délai 0.2min · rebond 63% (76/114) (MFE +1.69%)
   - −1.5% : fill 30min 48% · séance 65% (104/159) · gap 21% · délai 1.3min · rebond 58% (72/104) (MFE +1.84%)
   - −2.0% : fill 30min 44% · séance 62% (98/159) · gap 18% · délai 4.5min · rebond 66% (72/98) (MFE +1.89%)
   - −3.0% : fill 30min 30% · séance 47% (80/159) · gap 9% · délai 8.9min · rebond 73% (66/80) (MFE +1.88%)
   - −4.0% : fill 30min 21% · séance 39% (68/159) · gap 6% · délai 15.4min · rebond 72% (54/68) (MFE +1.92%)
   - −5.0% : fill 30min 14% · séance 30% (53/159) · gap 3% · délai 38.9min · rebond 66% (39/53) (MFE +2.1%)
- **Stop « survie au bruit »** (creux NORMAL d'une trajectoire pourtant gagnante → ne jamais couper au-dessus) :
   - capter +1.0% : creux à tolérer méd −0.44% (p90 −3.17%) → stop au-delà de −1.93% (survit 80% du bruit)
   - capter +2.0% : creux à tolérer méd −0.66% (p90 −3.07%) → stop au-delà de −1.96% (survit 80% du bruit)
   - capter +3.0% : creux à tolérer méd −0.7% (p90 −2.29%) → stop au-delà de −1.88% (survit 80% du bruit)
- Zig-zag intra-séance (seuil 0.5% · n=1324 jambes) : jambe baissière méd −1.26% (p90 −3.04%) · ~14.0 jambes/séance
- **Fishing selon l'ouverture** (tu vois le gap au pré-open ; comptes bruts entre parenthèses) :
   - **gap-down** (59 séances) :
      · −1.0% : fill 95% (56/59) · rebond 52% (33/56)
      · −2.0% : fill 93% (54/59) · rebond 60% (37/54)
      · −3.0% : fill 80% (49/59) · rebond 64% (38/49)
      · −4.0% : fill 68% (42/59) · rebond 70% (35/42)
      · −5.0% : fill 59% (35/59) · rebond 68% (27/35)
   - **flat** (11 séances) :
      · −1.0% : fill 83% (10/11) · rebond 66% (7/10)
      · −2.0% : fill 74% (9/11) · rebond 65% (7/9)
      · −3.0% : fill 74% (9/11) · rebond 73% (7/9)
      · −4.0% : fill 68% (8/11) · rebond 85% (6/8)
      · −5.0% : fill 55% (7/11) · rebond 63% (5/7)
   - **gap-up** (89 séances) :
      · −1.0% : fill 58% (48/89) · rebond 74% (36/48)
      · −2.0% : fill 40% (35/89) · rebond 74% (28/35)
      · −3.0% : fill 22% (22/89) · rebond 92% (21/22)
      · −4.0% : fill 16% (18/89) · rebond 72% (13/18)
      · −5.0% : fill 8% (11/89) · rebond 60% (7/11)
- **P(clôture VERTE) selon le drive 15min** (n=160) : 44% en base · 62% si les 15 1res min sont vertes (75 cas) · 31% si rouges (85 cas) — même proba, 3 conditions (l'écart = pouvoir prédictif)
- **Fenêtre du début la PLUS prédictive** (balayage 5min→306min, n=160) : COUDE à **10min** → P(séance verte=clôture>ouverture) 63% si début vert vs 28% si rouge (base 44% · écart 34 pts) ; prédictivité sature ensuite (plafond brut 284min ~trivial proche clôture)
- **GESTION si rempli & vert au coude** (cond. vert au coude, n=78) : tient le vert **63%** · continue >prix actuel 51% ; creux résiduel méd -2.33% (q20 -4.61%) → **SL/trailing à −4.61%** sous le prix (survit 80% du bruit) ; potentiel restant MFE méd +2.95% / q75 +5.39% → **scale +2.95% / runner +5.39%**, sortie à la clôture
  - **si ROUGE au coude** (n=82) : edge inversé — récupère vert seulement **28%** (continue à baisser 61%) → **RÉDUIRE ~72%** de la position, garder un petit runner (≈ taille des odds de récup.) à **stop large −6.99%** (au-delà de la MAE q10 -6.99%), cible rebond +2.08% ; ne PAS se contenter de serrer le SL (balayé sur le bruit)
- Bandes d'excursion forward depuis l'open (QUANTILES, pas des probas : 90% des séances entre q05 et q95) :
   - 30min (n=160) : retour [-4.33% .. +4.1%] · haut q95 +5.94% · bas q05 -5.72%
   - 60min (n=160) : retour [-4.39% .. +4.55%] · haut q95 +6.48% · bas q05 -5.91%
   - 2h (n=160) : retour [-5.15% .. +5.34%] · haut q95 +7.16% · bas q05 -6.63%
   - 4h (n=160) : retour [-5.33% .. +6.48%] · haut q95 +7.84% · bas q05 -7.2%
   - 6h (n=160) : retour [-6.3% .. +7.83%] · haut q95 +8.85% · bas q05 -7.75%
   - session (n=160) : retour [-7.87% .. +8.67%] · haut q95 +10.28% · bas q05 -9.9%


## 🚀 RIDER DE JOUR DE TENDANCE — playbook climb / autoloop (5 s, conditionné trend-up)

_Symétrique du fishing : quand l'actif imprime un JOUR DE HAUSSE PROPRE, on CHEVAUCHE la tendance (climb = monte TP+SL de concert ; autoloop = ré-entrée sur les replis qui rebondissent) au lieu de scalper le retour à la moyenne. Stats sur séances trend-up uniquement, pondérées récence. Observe-only._
- **Éligibilité** : 6.2% des séances sont trend-up (mild 0% / strong 6.2%) · base = 10 séances trend-up (n_eff 6.4)
- **ARMER** : fenêtre la + prédictive = **120 min** → P(reste trend-up à la clôture) **38%**. Lecture précoce 30 min : signature présente → 16% vs absente 2% (base 6%)
- **RIDER — replis (autoloop)** : profondeur médiane 0.98% (p75 1.4% / p90 1.99%) · ~5.0 replis/séance, durée méd 45.0 min. P(nouveau plus-haut après repli) :
   - −0.5% → **90%** (reprise méd 24.99 min, n=53)
   - −1.0% → **91%** (reprise méd 44.55 min, n=28)
   - −1.5% → **80%** (reprise méd 50.92 min, n=16)
   - −2.0% → **85%** (reprise méd 52.07 min, n=12)
   - −3.0% → **100%** (reprise méd 60.96 min, n=4)
- **RIDER — climb (trail + cibles)** : trail **−1.99%** (p90, défaut prudent ; serré/agressif −1.4%) ; extension open→close méd +8.74% (q75 +9.27% / q95 +13.89%), MFE méd +9.37% / q90 +14.21%
   - Échelle scale-out : +9.37% (33%) / +10.06% (33%) / +14.21% (34%)
- **DÉSARMER** : repli > **−1.99%** depuis le plus-haut = décay → P(retournement) **15%** (préavis méd 36.46 min, n=1) → CLIMB_STOP/AUTOLOOP_STOP. Blow-off > +14.21% : P(retournement après) 0% (mèche méd 2.71%)
- **CONTEXTE** : la dernière heure tient les gains 78% du temps (retour médian dernière heure +1.29%)


## Timing d'entrée (observe-only)

- **Verdict timing** : neutre
- Proximité zone : 0.25/2 | R/R T1 : 2.0 | extension : normal
_Le timing n'entre PAS dans le score de santé : un actif sain peut afficher un timing d'entrée défavorable (et inversement)._


## Positioning & factor

**Factor** : R² 0.58 · part idiosyncratique 0.42
**Short/Insider** : SI —% | insider — | verdict neutral
**Options** : indisponible


## Event risk & invalidation

**Gate event par horizon** _(gel = ne pas ouvrir un plan qui couvrirait l'event)_ :
- **intraday** : 🟢 LIVE
- **swing** : ❄️ GELÉ jusqu'au 2027-01-08 — US Employment Situation (NFP / unemployment / earnings) (J-5 sess · macro taux)
- **deep** : ❄️ GELÉ jusqu'au 2027-01-08 — US Employment Situation (NFP / unemployment / earnings) (J-5 sess · macro taux)


## Indicateurs (résumé)

- **RSI** : 54.9  _(neutre)_
- **ADX** : 10.6  _(pas de tendance nette)_
- **MACD** : hist 0.673  _(pas de croisement recent)_
- **BB** : %B 0.69 · largeur 15.8%
- **ATR** : 6.02 (26.0e pct 1a)  _(volatilite normale)_
- **OBV/CMF** : OBV rising · CMF 0.158  _(accumulation)_
- **Vol ratio** : 0.43  _(volume atone)_
- **Choppiness** : 52.5  _(transition)_
- **MA** : MA20 108.0 · MA50 107.15 · MA200 117.67  _(prix > MA20)_
- **Dist MA** : MA20 +3.0% · MA50 +3.8% · MA200 -5.5%


---

_Bulletin compact généré depuis `<TICKER>_report_data.json` (866549 bytes source)._  
_Sans overlay Claude — fallback narratif pipeline baseline (à reviser pour enrichissement)._
