# AL2SI

**Generated** : 2026-12-22T21:51:20.058744+00:00  
**Couverture** : bulletin complet  
> ⚠️ **Données suspectes** : volatilité réalisée 7.3 %/j très élevée — vérifier la qualité des barres avant de se fier au bulletin.  

**Santé technique** : 4/10 — **Rating** : Unknown  
_(score = santé technique durable ; le rating = tradabilité/EV. Timing d'entrée distinct ci-dessous — audit §A3.)_  
**Subtitle** : indeterminate · volatilite low · €17.48  

> ❄️ **EVENT-FROZEN** — horizon gelé jusqu'au 2026-12-23 — US PCE Price Index (headline) — Personal Income & Outlays (J-1 sess · macro taux)  
> ↳ spot €17.48 (+1.2% vs entrée) · entrée €17.27 · stop €16.94 · T1 €17.77 · R/R 1.52  
> ↳ ¼-Kelly 0.0 · _first-passage 5 s RÉEL intra-séance (vrai ordre intrabar, n=125 séances) · non recalibrée track-record (n=0)_  
> ↳ stop −1.93% cohérent avec le bruit 5 s (EV-optimal ≈ −1.5%)  

## Régime & alignement multi-TF

- **Daily** : range (trend-range)  
- **H4** : range | **H1** : down  
- **Flag multi-TF** : mixed (score 2)


## Lecture chartiste

Plan privilegie A (intraday), composite 4/10, conviction 'Unknown'.


## Plans d'achat — Swing / Deep (methode v4)

_Cloture 2026-12-22 : 17.48 · ATR Wilder 1.52 (8.7 %)_
- **Swing** : plage **15.72 → 14.65** (-10.06 % a -16.18 % sous la cloture, 0.7 ATR) — touchee 50 % → 30 % du temps en 10 seances ; supports reels dans la plage : 15.0-15.1 (B) ; 14.2-14.94 (B). stop INDICATIF 12.24 (-16.46 % sous le bas ; sous le support 13.0-13.54 (- 0,5 ATR)).
- **Deep** : plage **14.65 → 11.62** (-16.18 % a -33.55 % sous la cloture, 2.0 ATR) — touchee 43 % → 15 % du temps en 20 seances ; supports reels dans la plage : 14.2-14.94 (B) ; 13.0-13.54 (A) ; 12.08-12.4 (A) ; 11.22-11.84 (A). stop INDICATIF 9.34 (-19.59 % sous le bas ; sous le support 10.1-10.82 (- 0,5 ATR)).
- ACHAT PAS CHER : inactif (2.74 ATR sous le plus haut 20 s., RSI(2) 34.9 ; seuils 4,7 ATR, ou RSI(2) < 10 et 3 ATR).
- Supports reels sous le cours (pour le Warden) : 16.1-16.65 (B, -4.75 %) ; 15.0-15.1 (B, -13.62 %) ; 14.2-14.94 (B, -14.53 %) ; 13.0-13.54 (A, -22.54 %) ; 12.08-12.4 (A, -29.06 %) ; 11.22-11.84 (A, -32.27 %)
- Resistances reelles au-dessus : 19.75-20.4 (A, 12.99 %) ; 20.8-21.05 (B, 18.99 %) ; 21.64-21.64 (C, 23.8 %) ; 22.6-23.06 (B, 29.29 %)
- _Swing et Deep sont des PLAGES d'achat contigues (decote croissante) : il n'y a pas de point optimal, la profondeur fait l'avantage (rejeu 2001-2026), pas l'emplacement exact d'un niveau ; le stop est INDICATIF, le Warden decide ; le signal ACHAT PAS CHER est le seul avantage prouve contre un achat au hasard._


## Risque mesuré — ce qui borne (et ce qui ne borne pas) la perte

- 🔴 **Régime de gap : gap_prone** — p_breach(-3 %)=3.83 % >= 3 % — franchissements FREQUENTS ; la reponse est une TAILLE plus faible, pas un stop plus large
- **Au stop du plan (12.58 %)** : le gap seul le franchit 0.547 % des séances (7 fois sur 1280).
   - exécution **12.793 pt plus bas** dans le cas TYPIQUE (médiane), 31.677 au p90, **40.887 au pire**
   - perte réelle **28.883 %** en moyenne _(tirée par la queue)_, jusqu'à **53.467 %** — au lieu des 12.58 % annoncés par la distance
   - coût AMORTI sur toutes les séances : 0.0892 % _(ce que le gap coûte en moyenne, pas ce qu'il coûte le jour où il frappe)_
   - ⚠ seulement 7 franchissement(s) observé(s) : montants indicatifs, pas des espérances fiables. La médiane résiste mieux que la moyenne à un si petit nombre.
  - ⚠ **Sur un titre gap-prone, la réponse est une TAILLE plus faible, PAS un stop plus large** : élargir échange de la fréquence contre de la sévérité (T1). Ne jamais proposer d'élargir un stop en invoquant le gap.
- Chocs d'ouverture : p05 -2.622 % | p01 -7.775 % | pire -53.467 % _(sur 1280 séances)_
- **P(stop avant cible)** _(source : daily, 1281 séances — à préférer au 5 s sur swing et deep, où celui-ci ne dispose que d'une trentaine d'observations effectives)_ :
   - intraday : **0.5853** [0.511 ; 0.6568] _(largeur 14.6 pt, n_eff 173.1)_
   - swing : **0.3161** [0.2688 ; 0.3665] _(largeur 9.8 pt, n_eff 345.8)_
   - deep : **0.4173** [0.3662 ; 0.4698] _(largeur 10.4 pt, n_eff 345.8)_
- **VaR/CVaR à 1 j (fenêtre adaptative, 420 séances)** : VaR **-7.45 %** | CVaR **-13.57 %** | vol 6.73 %/j
   - _fenêtre arrêtée : rupture de regime a 480 seances en arriere (volatilite 4.36 % contre 7.06 % aujourd'hui, rapport 0.62)_
   - _C'est CETTE fenêtre qu'il faut utiliser pour dimensionner : ni l'année civile (arbitraire) ni l'historique complet (qui mélange des régimes sans rapport)._
- 5 jours **mesuré** : VaR -15.82 % vs -14.48 % si l'on extrapolait par √5 _(rapport 1.092 ; < 1 = le √5 surestime)_
- **β de baisse : 1.2731** (β de hausse 1.0111, asymétrie 1.2591) vs FCHI — 622 séances de repli, historique complet
   - ⚠ le β de baisse récent vaut 1.952× celui de l'historique complet : la sensibilité du titre au marché a changé.


## Echelle Warden — OU poser le stop

- **Verdict : AUCUN couple (stop, cible) ne tient les contraintes. Ce n'est pas un defaut du calcul : la structure est trop loin sous le spot pour qu'un stop structurel soit rentable a ces cibles. Le levier de fond n'est PAS la distance du stop mais la TAILLE de la ligne — voir `min_target_for_rr` pour savoir a partir de quelle cible chaque stop redeviendrait defendable. **MAIS ON POSE QUAND MEME** : `best_effort` porte le moins mauvais couple, non conforme et marque comme tel. Laisser la ligne NUE est pire — rien n'y coupe la baisse avant la perte du notionnel investi ; un stop ne borne pas la perte (un gap l'execute sous son seuil), il la limite en esperance.**
- **Couple retenu** : stop 17.2027 sur atr_grid (0.25 ATR, 1.587 %) — p(stop avant cible) 0.9061 [0.87 ; 0.93], R/R 16.378, perte reelle 1.924 % (gap inclus), CVaR 7.691 %, EV -0.0435 % — **NON CONFORME (best_effort — proposition de derniere main)**
   - severite des violations : 1.468 (somme des depassements RELATIFS a chaque seuil ; c'est elle qui a departage, l'esperance ne tranchant qu'a severites egales)
   - viole : cible atteinte seulement 3.4 % du temps (< 15 %) meme a 10 seances : le R/R de 16.38 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
   - viole : p_stop_first 0.906, borne haute 0.933 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
- Budget de queue : **12.0 %** du notionnel (temoin fige) — ⚠ le budget DERIVE a bien ete calcule, et **il ne differencie plus rien** : 22 des 22 lignes protegeables butent sur une borne. Il est donc CITE mais ne dimensionne pas — une mesure inutilisable ne dimensionne jamais.
   - le noyau permanent preleve 21.8 % de la queue et il ne reste que -72.15 EUR a partager. Prix du risque -0.016 : chaque ligne devrait ramener sa perte de queue a ce multiple — autant dire que c'est hors d'atteinte.
   - **Le geste n'est pas de resserrer les stops, c'est de reduire la TAILLE.** Proposer des stops tres serres ici reviendrait a s'appuyer sur un chiffre qui dit precisement que le probleme est ailleurs.
- Candidats (la structure propose, la statistique elimine) :
   - 🔴 support a 0.75 ATR (stop 7.585 %) — p(stop avant cible) 0.603 [0.55 ; 0.65], R/R 3.216, perte reelle 9.797 % (gap inclus), EV -0.1969 % — **REFUSE**
      - refuse : cible atteinte seulement 13.1 % du temps (< 15 %) meme a 10 seances : le R/R de 3.22 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.603, borne haute 0.653 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : CVaR 95 % 30.50 % > budget 12.00 %
      - ⚠ support DETECTE a 0.75 ATR du spot — compartiment <1, mesure a 49.6 % de casse (IC clusterise [0.466 ; 0.525] sur 1247 touches, registre point-in-time). C'est un pile ou face : l'ancrage n'apporte rien de plus qu'une distance arbitraire et rapproche le stop du bruit. Si c'est le seul disponible, la ligne n'est pas ancrable et le levier redevient la TAILLE.
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.20 %) : P(cible) 13.1 % x 31.51 % + P(rien) 26.6 % x 5.95 % ne couvrent pas P(stop) 60.3 % x 9.80 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_based a 1.5 ATR (stop 9.519 %) — p(stop avant cible) 0.496 [0.44 ; 0.55], R/R 2.535, perte reelle 12.43 % (gap inclus), EV 0.2219 % — **REFUSE**
      - refuse : cible atteinte seulement 14.3 % du temps (< 15 %) meme a 10 seances : le R/R de 2.53 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : R/R 2.53 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 31.69 % > budget 12.00 %
   - 🟢 support a 3.55 ATR (stop 25.377 %) — p(stop avant cible) 0.137 [0.10 ; 0.18], R/R 1.028, perte reelle 30.641 % (gap inclus), EV 1.4591 % — **REFUSE**
      - refuse : R/R 1.03 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.26 % > budget 12.00 %
   - 🟢 support a 4.87 ATR (stop 33.729 %) — p(stop avant cible) 0.0929 [0.07 ; 0.13], R/R 0.637, perte reelle 49.455 % (gap inclus), EV 0.3244 % — **REFUSE**
      - refuse : R/R 0.64 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.34 % > budget 12.00 %
   - ⚪ atr_grid a 0.25 ATR (stop 1.587 %) — p(stop avant cible) 0.9061 [0.87 ; 0.93], R/R 16.378, perte reelle 1.924 % (gap inclus), EV -0.0435 % — **REFUSE**
      - refuse : cible atteinte seulement 3.4 % du temps (< 15 %) meme a 10 seances : le R/R de 16.38 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.906, borne haute 0.933 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.04 %) : P(cible) 3.4 % x 31.51 % + P(rien) 5.9 % x 10.35 % ne couvrent pas P(stop) 90.6 % x 1.92 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - 🔴 grid_snapped a 0.75 ATR (stop 6.652 %) — p(stop avant cible) 0.6365 [0.58 ; 0.69], R/R 3.558, perte reelle 8.855 % (gap inclus), EV -0.2167 % — **REFUSE**
      - refuse : cible atteinte seulement 12.3 % du temps (< 15 %) meme a 10 seances : le R/R de 3.56 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.636, borne haute 0.686 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : CVaR 95 % 30.36 % > budget 12.00 %
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.22 %) : P(cible) 12.3 % x 31.51 % + P(rien) 24.0 % x 6.39 % ne couvrent pas P(stop) 63.6 % x 8.85 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 1.75 ATR (stop 11.106 %) — p(stop avant cible) 0.4219 [0.37 ; 0.47], R/R 2.211, perte reelle 14.249 % (gap inclus), EV 0.5509 % — **REFUSE**
      - refuse : cible atteinte seulement 14.9 % du temps (< 15 %) meme a 10 seances : le R/R de 2.21 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : R/R 2.21 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 31.69 % > budget 12.00 %
   - ⚪ atr_grid a 2.0 ATR (stop 12.692 %) — p(stop avant cible) 0.3645 [0.32 ; 0.42], R/R 1.912, perte reelle 16.477 % (gap inclus), EV 0.6994 % — **REFUSE**
      - refuse : R/R 1.91 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 33.70 % > budget 12.00 %
   - ⚪ atr_grid a 2.25 ATR (stop 14.279 %) — p(stop avant cible) 0.3199 [0.27 ; 0.37], R/R 1.695, perte reelle 18.59 % (gap inclus), EV 0.5632 % — **REFUSE**
      - refuse : R/R 1.69 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 34.73 % > budget 12.00 %
   - ⚪ atr_grid a 2.5 ATR (stop 15.865 %) — p(stop avant cible) 0.2823 [0.24 ; 0.33], R/R 1.552, perte reelle 20.305 % (gap inclus), EV 0.7485 % — **REFUSE**
      - refuse : R/R 1.55 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 34.73 % > budget 12.00 %
   - ⚪ atr_grid a 2.75 ATR (stop 17.452 %) — p(stop avant cible) 0.2545 [0.21 ; 0.30], R/R 1.425, perte reelle 22.11 % (gap inclus), EV 0.8167 % — **REFUSE**
      - refuse : R/R 1.43 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 35.87 % > budget 12.00 %
   - ⚪ atr_grid a 3.0 ATR (stop 19.038 %) — p(stop avant cible) 0.2197 [0.18 ; 0.27], R/R 1.268, perte reelle 24.849 % (gap inclus), EV 0.9905 % — **REFUSE**
      - refuse : R/R 1.27 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.26 % > budget 12.00 %
   - 🟢 grid_snapped a 3.55 ATR (stop 24.444 %) — p(stop avant cible) 0.1428 [0.11 ; 0.18], R/R 1.051, perte reelle 29.973 % (gap inclus), EV 1.4755 % — **REFUSE**
      - refuse : R/R 1.05 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.26 % > budget 12.00 %
   - ⚪ atr_grid a 4.5 ATR (stop 28.557 %) — p(stop avant cible) 0.1059 [0.08 ; 0.14], R/R 0.861, perte reelle 36.598 % (gap inclus), EV 1.3463 % — **REFUSE**
      - refuse : R/R 0.86 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 45.46 % > budget 12.00 %
   - 🟢 grid_snapped a 4.87 ATR (stop 32.796 %) — p(stop avant cible) 0.0994 [0.07 ; 0.13], R/R 0.699, perte reelle 45.106 % (gap inclus), EV 0.6109 % — **REFUSE**
      - refuse : R/R 0.70 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 55.81 % > budget 12.00 %
   - ⚪ atr_grid a 5.5 ATR (stop 34.903 %) — p(stop avant cible) 0.0872 [0.06 ; 0.12], R/R 0.621, perte reelle 50.729 % (gap inclus), EV 0.543 % — **REFUSE**
      - refuse : R/R 0.62 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.34 % > budget 12.00 %
   - ⚪ atr_grid a 6.0 ATR (stop 38.076 %) — p(stop avant cible) 0.0772 [0.05 ; 0.11], R/R 0.593, perte reelle 53.161 % (gap inclus), EV 0.6516 % — **REFUSE**
      - refuse : R/R 0.59 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.34 % > budget 12.00 %
   - ⚪ atr_grid a 6.5 ATR (stop 41.249 %) — p(stop avant cible) 0.0712 [0.05 ; 0.10], R/R 0.576, perte reelle 54.689 % (gap inclus), EV 0.8396 % — **REFUSE**
      - refuse : R/R 0.58 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.34 % > budget 12.00 %
   - ⚪ atr_grid a 7.0 ATR (stop 44.422 %) — p(stop avant cible) 0.0681 [0.05 ; 0.10], R/R 0.567, perte reelle 55.556 % (gap inclus), EV 0.8478 % — **REFUSE**
      - refuse : R/R 0.57 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.34 % > budget 12.00 %
   - ⚪ atr_grid a 7.5 ATR (stop 47.595 %) — p(stop avant cible) 0.0654 [0.04 ; 0.10], R/R 0.552, perte reelle 57.113 % (gap inclus), EV 0.7783 % — **REFUSE**
      - refuse : R/R 0.55 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 60.02 % > budget 12.00 %
   - ⚪ atr_grid a 8.0 ATR (stop 50.768 %) — p(stop avant cible) 0.0605 [0.04 ; 0.09], R/R 0.522, perte reelle 60.356 % (gap inclus), EV 0.8208 % — **REFUSE**
      - refuse : R/R 0.52 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 62.37 % > budget 12.00 %
- ⚠ **Un ancrage marque `faible` est un support DETECTE a moins de 1 ATR du spot : mesure a 51 % de casse (pile ou face, IC clusterise [0,474 ; 0,545]) contre ~35 % au-dela. Il est GARDE comme candidat, jamais refuse en silence — mais si c est le seul disponible, la ligne n est pas ancrable et le levier redevient la TAILLE.**
- ⚠ `anchor_quality: non mesure` ne veut PAS dire mauvais : la mesure porte sur les supports DETECTES, pas sur un multiple d ATR ni sur un bas de canal.


## Distances ATR x horizon — p(touche) a 1 / 5 / 20 seances

- Reference : spot 17.48, ATR14 1.1093 (6.346 % du cours). **Les prix ci-dessous sont ancres sur ce spot de cloture : les REANCRER sur le prix vivant avant de poser.**
- **Horizon = consigne operateur.** intraday -> 1 seance ; SANS PRECISION -> swing, 5 seances ; positionnel/long -> 20.
- **Bornes appliquees d'office par le calculateur** : aucune tranche touchee plus de **45.0 %** du temps a l'horizon retenu ; aucune sous le **bruit journalier** du titre (0.394 ATR = 2.5 % du cours, soit l'excursion adverse mediane d'une seance) ; deux tranches jamais separees par moins que ce bruit. Ce sont des DEFAUTS DU MODULE : ils cedent avant toute consigne, et le rapport le dit.

| distance | % du cours | prix (spot ref) | p(touche) 1s | p(touche) 2s | p(touche) 3s | p(touche) 5s | p(touche) 10s | p(touche) 20s |
|---|---|---|---|---|---|---|---|---|
| 0.05 ATR | 0.317 % | 17.4245 | 87.94 % | 91.27 % | 93.32 % | 94.78 % | 95.85 % | 97.3 % |
| 0.1 ATR | 0.635 % | 17.3691 | 83.14 % | 87.54 % | 90.47 % | 92.32 % | 94.26 % | 96.3 % |
| 0.15 ATR | 0.952 % | 17.3136 | 78.73 % | 83.71 % | 87.33 % | 89.07 % | 92.28 % | 95.2 % |
| 0.2 ATR | 1.269 % | 17.2581 | 72.65 % | 79.39 % | 83.3 % | 85.83 % | 89.91 % | 93.11 % |
| 0.25 ATR | 1.587 % | 17.2027 | 65.98 % | 74.58 % | 79.17 % | 82.58 % | 87.73 % | 91.51 % |
| 0.35 ATR | 2.221 % | 17.0917 | 54.12 % | 65.06 % | 70.83 % | 75.69 % | 82.79 % | 88.01 % |
| 0.5 ATR | 3.173 % | 16.9254 | 40.0 % | 53.39 % | 61.79 % | 69.0 % | 78.34 % | 85.61 % |
| 0.75 ATR | 4.76 % | 16.648 | 22.06 % | 37.29 % | 46.56 % | 55.51 % | 67.66 % | 77.22 % |
| 1.0 ATR | 6.346 % | 16.3707 | 12.45 % | 24.73 % | 33.4 % | 44.0 % | 57.67 % | 69.43 % |
| 1.25 ATR | 7.933 % | 16.0934 | 7.25 % | 17.66 % | 24.66 % | 36.32 % | 50.74 % | 63.04 % |
| 1.5 ATR | 9.519 % | 15.8161 | 3.63 % | 11.38 % | 17.39 % | 28.64 % | 43.42 % | 56.44 % |
| 2.0 ATR | 12.692 % | 15.2614 | 0.98 % | 5.3 % | 9.63 % | 16.73 % | 31.45 % | 44.86 % |
| 2.5 ATR | 15.865 % | 14.7068 | 0.1 % | 2.36 % | 4.81 % | 9.74 % | 21.36 % | 34.97 % |
| 3.0 ATR | 19.038 % | 14.1521 | 0.1 % | 1.08 % | 2.55 % | 6.79 % | 15.23 % | 27.27 % |
| 4.0 ATR | 25.384 % | 13.0429 | 0.0 % | 0.79 % | 1.47 % | 2.95 % | 8.7 % | 18.28 % |
| 6.0 ATR | 38.076 % | 10.8243 | 0.0 % | 0.0 % | 0.29 % | 0.79 % | 2.97 % | 9.79 % |

**A quelle distance poser pour n'etre sorti que p % du temps** (lecture INVERSE — c'est elle qui sert a arbitrer) :

| horizon | p=75 % | p=50 % | p=45 % | p=33 % | p=25 % | p=20 % | p=10 % | p=5 % |
|---|---|---|---|---|---|---|---|---|
| **1 s.** | 0.18 ATR | 0.39 ATR | 0.45 ATR | 0.60 ATR | 0.71 ATR | 0.80 ATR | 1.12 ATR | 1.41 ATR |
| **2 s.** | 0.25 ATR | 0.55 ATR | 0.63 ATR | 0.83 ATR | 0.99 ATR | 1.17 ATR | 1.61 ATR | 2.05 ATR |
| **3 s.** | 0.30 ATR | 0.69 ATR | 0.78 ATR | 1.01 ATR | 1.24 ATR | 1.41 ATR | 1.98 ATR | 2.48 ATR |
| **5 s.** | 0.36 ATR | 0.87 ATR | 0.98 ATR | 1.36 ATR | 1.65 ATR | 1.86 ATR | 2.48 ATR | 3.47 ATR |
| **10 s.** | 0.58 ATR | 1.27 ATR | 1.45 ATR | 1.94 ATR | 2.32 ATR | 2.61 ATR | 3.80 ATR | 5.29 ATR |
| **20 s.** | 0.82 ATR | 1.78 ATR | 1.99 ATR | 2.63 ATR | 3.25 ATR | 3.81 ATR | 5.95 ATR | hors grille |

**Distance optimale par horizon** (plage utile mesuree, puis meilleur point unique de cette plage) :
- **1 seance(s)** : plage utile 0.447–0.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.5 ATR (3.173 %, prix 16.9254), p(touche) 40.0 % (en stress 82.35 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ✅ optimum identifie (75.9 % des re-echantillons)
- **2 seance(s)** : plage utile 0.63–0.75 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.75 ATR (4.76 %, prix 16.648), p(touche) 37.29 % (en stress 83.33 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 31.8 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **3 seance(s)** : plage utile 0.78–1.0 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (6.346 %, prix 16.3707), p(touche) 33.4 % (en stress 86.27 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 26.8 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **5 seance(s)** : plage utile 0.978–1.25 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (6.346 %, prix 16.3707), p(touche) 44.0 % (en stress 95.1 %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 29.0 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **10 seance(s)** : plage utile 1.446–1.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.5 ATR (9.519 %, prix 15.8161), p(touche) 43.42 % (en stress 96.08 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 36.2 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **20 seance(s)** : plage utile 1.994–2.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 2.0 ATR (12.692 %, prix 15.2614), p(touche) 44.86 % (en stress 97.03 %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 42.5 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.

- p(touche) = part des fenetres de N seances ou le prix est venu chercher un stop pose a cette distance SOUS le prix d'entree de la fenetre. Mesure sur les barres reelles du titre, pas modelisee.

- **Ce que la mesure permet** : CE QUE LA MESURE PERMET, ET CE QU'ELLE NE PERMET PAS. Un bootstrap par blocs (800 re-echantillons, blocs de 20 seances) demande si l'optimum de croissance survit au re-echantillonnage. Resultat du 26/08 : A 1 SEANCE, NON — sur RHM le vainqueur ne gagne que 45,8 % des re-echantillons, sur MSTR 31,6 %. Il n'existe donc PAS d'arbitrage purement calculatoire de la distance intraday : le rendement ne distingue pas les distances proches. C'est un resultat, pas une lacune — il dit que d'autres criteres (tolerance de sortie via `inverse_by_horizon`, niveau structurel, marge) peuvent trancher SANS RIEN COUTER en rendement mesure. A 5 et 20 seances sur RHM l'optimum EST identifie, et il est au maximum de la grille : le rendement pur veut le stop le plus large, et ce qui l'en empeche est le PORTEFEUILLE (cash rendu, marge), pas la ligne.
- **Comment choisir** : LE CHOIX DE LA DISTANCE EST UN ARBITRAGE, PAS UNE LECTURE. 1) L'horizon vient de la consigne. 2) Fixer une TOLERANCE DE SORTIE — combien de fois sur dix accepte-t-on d'etre stoppe a cet horizon ? 3) Lire `inverse_by_horizon[<H>].p<XX>` : c'est la distance qui realise cette tolerance SUR CE TITRE. 4) Croiser avec la plage utile (`optimal_by_horizon[<H>].range_atr`) et avec `ordinary_pct`, qui dit ce que la distance rapporte. 5) Si `best_is_corner` est vrai, ne PAS citer `best_atr` comme un optimum : l'objectif est monotone, il n'y a pas de point interieur, et c'est la tolerance qui doit trancher. 6) Annoncer la distance retenue AVEC sa p(touche) : c'est le seul chiffre qui permet a l'operateur de contester le choix.


## Edge, scénarios & sizing

- EV/risk : -0.008 | EV/share : €-0.003 | p_fill : —
- P(cible avant stop) _(first-passage MC, la proba OCO)_ : T1 39 % | T2 — | T3 —
- Kelly (position) : f* 0.0 | ¼-Kelly 0.0 _(fraction du capital ; ¼-Kelly recommandé ; Kelly ≤ 0 ⇒ mise optimale nulle ⇒ Pass, même si l'EV blended scale-out reste marginalement positive)_
- Calibration des probas : _first-passage 5 s RÉEL intra-séance (vrai ordre intrabar, n=125 séances) · non recalibrée track-record (n=0)_
- Régime probabiliste (posterior HMM, intraday) : bull 18.0 | bear 5.0 | side 77.0  _(probas d'ÉTAT de régime, bornées [5,85]% ; ≠ Monte-Carlo de l'EV ci-dessus)_
- Sizing : notional réel — (= 0 part(s) × prix) · cible 0.0


## Microstructure intraday (5 s réel · 125 séances)

- **First-passage & EV RÉELS par horizon** _(vérité terrain 5 s, **pondérés par récence** demi-vie ≈120.0 séances → régime des ~2-3 dernières semaines dominant ; entrée au DIP ; n_eff = échantillon effectif ; à comparer à l'EV GBM — le GBM tend à sur-estimer)_ :
  - **intraday** (entrée dip −1.186% → cible +2.875% / stop −1.927%, p_fill 77%, n_eff≈82.6) : P(cible|rempli) **33%** · **EV/risk -0.123** (×p_fill ; si rempli -0.31% du capital)
  - **swing** (entrée dip −2.616% → cible +20.463% / stop −10.232%, p_fill 66%, n_eff≈76.2) : P(cible|rempli) **10%** · **EV/risk -0.104** (×p_fill ; si rempli -1.61% du capital)
  - **deep** (entrée dip −4.033% → cible +22.252% / stop −11.126%, p_fill 62%, n_eff≈69.7) : P(cible|rempli) **13%** · **EV/risk -0.057** (×p_fill ; si rempli -1.01% du capital)
- Courbe de touche réelle (high atteint, en séance) : +0.5%→85% · +1.0%→74% · +2.0%→66% · +3.0%→50% · +5.0%→34% · +8.0%→17%
- Range intraday médian 6.93% (p90 16.1%) · excursion haute méd. +2.93% / basse méd. −3.31%
- Profil de vol intra : ouverture 4.806% vs midi 1.518% vs clôture 1.661% _(ouverture ~3.2× plus volatile → privilégier/éviter selon le setup)_
- **Asset Behavior Profiler** (160 séances, frais pipeline) : **choppy-dominant (trend-following risqué)** _(jours choppy 90% · range 9% · trend ↑1%/↓0% ; spike-down 74% · recovery-V 27%)_
- **Régime intraday** : **chop** _(efficiency 0.114 ; mean-reverting — autocorr -0.07)_ ; drift intra méd. 0.151% ; recovery-V 25%
- **σ réalisé intraday** 4.419% (sans gap overnight) — le MC l'utilise pour l'horizon intraday (le σ daily, plus élevé, surestimait les touches)
- Opening range (30min) : cassure haut 49% / bas 71% / whipsaw 21%
- POC intraday (dernière séance, temps-au-prix) : 26.6325 (VA 26.2575–26.7325 ; dernier close 26.53)


## 🎣 PRE-OUVERTURE FISHING — playbook début de séance (5 s)

_À appliquer au réveil ~30 min avant l'open US : où poser des limit/trailing buy AVANT l'ouverture (réf. = close de la veille), avec proba de remplissage et de rebond. Vérité terrain 5 s, pondérée récence._
- **▶ Plan recommandé** : achat **−5.0%** sous le close veille · fill 28% · rebond 91% · **stop −3.21%** sous le fill (sous le bruit) · cible +2.26% · R/R 0.7 (high win-rate)
- Gaps overnight (n=158) : méd. -0.0% · baisse 51% (gap-down >1% 16% · >2% 6%)
- Excursion ouverture 5min (n=160) : bas méd −0.93% (p90 −3.16%) · haut méd +0.82% · range méd 2.21%
- Excursion ouverture 15min (n=160) : bas méd −1.22% (p90 −3.92%) · haut méd +1.23% · range méd 2.91%
- Excursion ouverture 30min (n=160) : bas méd −1.42% (p90 −4.38%) · haut méd +1.57% · range méd 3.4%
- Excursion ouverture 60min (n=160) : bas méd −1.64% (p90 −5.26%) · haut méd +2.01% · range méd 4.04%
- **Niveaux d'achat fishing** (limit buy à −L% sous le close veille 26.62 ; rebond = P(prix +1.0% après fill, déclenche un réveil de gestion)) :
   - −0.5% : fill 30min 68% · séance 81% (125/158) · gap 30% · délai 0.1min · rebond 61% (81/125) (MFE +1.75%)
   - −1.0% : fill 30min 56% · séance 76% (120/158) · gap 16% · délai 0.4min · rebond 61% (79/120) (MFE +1.71%)
   - −1.5% : fill 30min 50% · séance 72% (107/158) · gap 8% · délai 2.4min · rebond 63% (68/107) (MFE +1.74%)
   - −2.0% : fill 30min 42% · séance 66% (98/158) · gap 6% · délai 7.8min · rebond 59% (60/98) (MFE +1.61%)
   - −3.0% : fill 30min 26% · séance 51% (79/158) · gap 3% · délai 31.2min · rebond 59% (53/79) (MFE +1.59%)
   - −4.0% : fill 30min 16% · séance 39% (65/158) · gap 2% · délai 55.8min · rebond 71% (49/65) (MFE +1.67%)
   - −5.0% : fill 30min 11% · séance 28% (50/158) · gap 2% · délai 48.7min · rebond 91% (46/50) (MFE +2.26%)
- **Stop « survie au bruit »** (creux NORMAL d'une trajectoire pourtant gagnante → ne jamais couper au-dessus) :
   - capter +1.0% : creux à tolérer méd −0.42% (p90 −2.9%) → stop au-delà de −1.95% (survit 80% du bruit)
   - capter +2.0% : creux à tolérer méd −0.58% (p90 −2.91%) → stop au-delà de −2.06% (survit 80% du bruit)
   - capter +3.0% : creux à tolérer méd −0.34% (p90 −3.18%) → stop au-delà de −2.05% (survit 80% du bruit)
- Zig-zag intra-séance (seuil 0.5% · n=1398 jambes) : jambe baissière méd −1.21% (p90 −2.94%) · ~16.0 jambes/séance
- **Fishing selon l'ouverture** (tu vois le gap au pré-open ; comptes bruts entre parenthèses) :
   - **gap-down** (53 séances) :
      · −1.0% : fill 95% (51/53) · rebond 58% (30/51)
      · −2.0% : fill 87% (46/53) · rebond 59% (26/46)
      · −3.0% : fill 76% (41/53) · rebond 59% (28/41)
      · −4.0% : fill 58% (34/53) · rebond 61% (23/34)
      · −5.0% : fill 44% (27/53) · rebond 92% (24/27)
   - **flat** (34 séances) :
      · −1.0% : fill 72% (25/34) · rebond 66% (17/25)
      · −2.0% : fill 54% (19/34) · rebond 49% (11/19)
      · −3.0% : fill 40% (15/34) · rebond 60% (9/15)
      · −4.0% : fill 37% (14/34) · rebond 77% (11/14)
      · −5.0% : fill 30% (11/34) · rebond 80% (10/11)
   - **gap-up** (71 séances) :
      · −1.0% : fill 61% (44/71) · rebond 63% (32/44)
      · −2.0% : fill 52% (33/71) · rebond 65% (23/33)
      · −3.0% : fill 34% (23/71) · rebond 59% (16/23)
      · −4.0% : fill 23% (17/71) · rebond 88% (15/17)
      · −5.0% : fill 13% (12/71) · rebond 100% (12/12)
- **P(clôture VERTE) selon le drive 15min** (n=160) : 42% en base · 56% si les 15 1res min sont vertes (77 cas) · 29% si rouges (83 cas) — même proba, 3 conditions (l'écart = pouvoir prédictif)
- **Fenêtre du début la PLUS prédictive** (balayage 5min→306min, n=160) : COUDE à **2:03** → P(séance verte=clôture>ouverture) 76% si début vert vs 15% si rouge (base 42% · écart 61 pts) ; prédictivité sature ensuite (plafond brut 252min ~trivial proche clôture)
- **GESTION si rempli & vert au coude** (cond. vert au coude, n=78) : tient le vert **76%** · continue >prix actuel 47% ; creux résiduel méd -2.0% (q20 -4.42%) → **SL/trailing à −4.42%** sous le prix (survit 80% du bruit) ; potentiel restant MFE méd +2.14% / q75 +3.25% → **scale +2.14% / runner +3.25%**, sortie à la clôture
  - **si ROUGE au coude** (n=82) : edge inversé — récupère vert seulement **15%** (continue à baisser 54%) → **RÉDUIRE ~85%** de la position, garder un petit runner (≈ taille des odds de récup.) à **stop large −4.15%** (au-delà de la MAE q10 -4.15%), cible rebond +1.5% ; ne PAS se contenter de serrer le SL (balayé sur le bruit)
- Bandes d'excursion forward depuis l'open (QUANTILES, pas des probas : 90% des séances entre q05 et q95) :
   - 30min (n=160) : retour [-4.12% .. +5.57%] · haut q95 +6.82% · bas q05 -5.16%
   - 60min (n=160) : retour [-4.85% .. +7.25%] · haut q95 +8.2% · bas q05 -6.05%
   - 2h (n=160) : retour [-4.79% .. +9.19%] · haut q95 +9.95% · bas q05 -6.15%
   - 4h (n=160) : retour [-5.98% .. +9.6%] · haut q95 +9.98% · bas q05 -7.39%
   - 6h (n=160) : retour [-5.66% .. +10.41%] · haut q95 +12.17% · bas q05 -8.1%
   - session (n=160) : retour [-7.13% .. +9.93%] · haut q95 +12.72% · bas q05 -8.49%


## 🚀 RIDER DE JOUR DE TENDANCE — non disponible

_Trop peu de séances trend-up (0) pour des stats fiables : 0% des séances seulement sont des jours de hausse propre — AL2SI = **volatil sans tendance propre (choppy)** (vol intra méd 4.85%). La stratégie « rider » réduit / s'abstient (la pêche aux gaps reste l'angle adapté)._


## Timing d'entrée (observe-only)

- **Verdict timing** : neutre
- Proximité zone : 0.25/2 | R/R T1 : 1.0 | extension : normal
_Le timing n'entre PAS dans le score de santé : un actif sain peut afficher un timing d'entrée défavorable (et inversement)._


## Positioning & factor

**Factor** : R² 0.27 · part idiosyncratique 0.73
**Short/Insider** : SI —% | insider — | verdict neutral
**Options** : indisponible


## Event risk & invalidation

**Gate event par horizon** _(gel = ne pas ouvrir un plan qui couvrirait l'event)_ :
- **intraday** : ❄️ GELÉ jusqu'au 2026-12-23 — US PCE Price Index (headline) — Personal Income & Outlays (J-1 sess · macro taux)
- **swing** : ❄️ GELÉ jusqu'au 2026-12-23 — US PCE Price Index (headline) — Personal Income & Outlays (J-1 sess · macro taux)
- **deep** : ❄️ GELÉ jusqu'au 2026-12-23 — US PCE Price Index (headline) — Personal Income & Outlays (J-1 sess · macro taux)


## Indicateurs (résumé)

- **RSI** : 34.0  _(momentum baissier)_
- **ADX** : 13.7  _(pas de tendance nette)_
- **MACD** : hist -0.06  _(bearish_recent)_
- **BB** : %B 0.3 · largeur 33.4%
- **ATR** : 1.11 (8.0e pct 1a)  _(volatilite basse)_
- **OBV/CMF** : OBV falling · CMF 0.042  _(neutre)_
- **Vol ratio** : 0.34  _(volume atone)_
- **Choppiness** : 47.8  _(transition)_
- **MA** : MA20 18.74 · MA50 20.06 · MA200 29.49  _(prix < MA20)_
- **Dist MA** : MA20 -6.7% · MA50 -12.9% · MA200 -40.7%


---

_Bulletin compact généré depuis `<TICKER>_report_data.json` (853941 bytes source)._  
_Sans overlay Claude — fallback narratif pipeline baseline (à reviser pour enrichissement)._
