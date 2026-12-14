# AL2SI

**Generated** : 2026-12-14T21:49:56.191825+00:00  
**Couverture** : bulletin complet  
> ⚠️ **Données suspectes** : volatilité réalisée 7.4 %/j très élevée — vérifier la qualité des barres avant de se fier au bulletin.  

**Santé technique** : 6/10 — **Rating** : Unknown  
_(score = santé technique durable ; le rating = tradabilité/EV. Timing d'entrée distinct ci-dessous — audit §A3.)_  
**Subtitle** : indeterminate · volatilite low · €19.10  

> ⛔ **STAND-DOWN** — NON ESTIMABLE — la source du rating est inéligible (source périmée (36 séance(s) de retard, drapeau lu sur first_passage_by_horizon)) ; aucun repli sur un autre moteur (R09)  
> ↳ spot €19.10 (+1.6% vs entrée) · entrée €18.80 · stop €17.96 · T1 €20.46 · R/R 1.98  
> ↳ _probas brutes, non calibrées · n=0_  

## Régime & alignement multi-TF

- **Daily** : range (trend-range)  
- **H4** : range | **H1** : range  
- **Flag multi-TF** : mixed (score 3)


## Lecture chartiste

Plan privilegie A (intraday), composite 6/10, conviction 'Unknown'.


## Plans d'achat — Swing / Deep (methode v4)

_Cloture 2026-12-14 : 19.1 · ATR Wilder 1.63 (8.54 %)_
- **Swing** : plage **17.24 → 16.07** (-9.74 % a -15.88 % sous la cloture, 0.72 ATR) — touchee 50 % → 30 % du temps en 10 seances ; supports reels dans la plage : 16.1-16.65 (B). stop INDICATIF 13.38 (-16.69 % sous le bas ; sous le support 14.2-15.0 (- 0,5 ATR)).
- **Deep** : plage **16.07 → 12.81** (-15.88 % a -32.93 % sous la cloture, 2.0 ATR) — touchee 43 % → 15 % du temps en 20 seances ; supports reels dans la plage : 14.2-15.0 (B) ; 13.24-13.54 (B) ; 12.4-13.2 (B). stop INDICATIF 10.54 (-17.69 % sous le bas ; sous le support 11.36-12.08 (- 0,5 ATR)).
- ACHAT PAS CHER : inactif (1.56 ATR sous le plus haut 20 s., RSI(2) 28.5 ; seuils 4,7 ATR, ou RSI(2) < 10 et 3 ATR).
- Supports reels sous le cours (pour le Warden) : 17.88-18.6 (A, -2.62 %) ; 16.1-16.65 (B, -12.83 %) ; 14.2-15.0 (B, -21.47 %) ; 13.24-13.54 (B, -29.11 %) ; 12.4-13.2 (B, -30.89 %) ; 11.36-12.08 (A, -36.75 %)
- Resistances reelles au-dessus : 19.75-20.4 (A, 3.4 %) ; 20.8-21.05 (B, 8.9 %) ; 22.6-23.38 (A, 18.32 %) ; 25.0-25.4 (A, 30.89 %)
- _Swing et Deep sont des PLAGES d'achat contigues (decote croissante) : il n'y a pas de point optimal, la profondeur fait l'avantage (rejeu 2001-2026), pas l'emplacement exact d'un niveau ; le stop est INDICATIF, le Warden decide ; le signal ACHAT PAS CHER est le seul avantage prouve contre un achat au hasard._


## Risque mesuré — ce qui borne (et ce qui ne borne pas) la perte

- 🔴 **Régime de gap : gap_prone** — p_breach(-3 %)=3.83 % >= 3 % — franchissements FREQUENTS ; la reponse est une TAILLE plus faible, pas un stop plus large
- **Au stop du plan (11.99 %)** : le gap seul le franchit 0.547 % des séances (7 fois sur 1280).
   - exécution **13.383 pt plus bas** dans le cas TYPIQUE (médiane), 32.267 au p90, **41.477 au pire**
   - perte réelle **28.883 %** en moyenne _(tirée par la queue)_, jusqu'à **53.467 %** — au lieu des 11.99 % annoncés par la distance
   - coût AMORTI sur toutes les séances : 0.0924 % _(ce que le gap coûte en moyenne, pas ce qu'il coûte le jour où il frappe)_
   - ⚠ seulement 7 franchissement(s) observé(s) : montants indicatifs, pas des espérances fiables. La médiane résiste mieux que la moyenne à un si petit nombre.
  - ⚠ **Sur un titre gap-prone, la réponse est une TAILLE plus faible, PAS un stop plus large** : élargir échange de la fréquence contre de la sévérité (T1). Ne jamais proposer d'élargir un stop en invoquant le gap.
- Chocs d'ouverture : p05 -2.622 % | p01 -7.775 % | pire -53.467 % _(sur 1280 séances)_
- **P(stop avant cible)** _(source : daily, 1281 séances — à préférer au 5 s sur swing et deep, où celui-ci ne dispose que d'une trentaine d'observations effectives)_ :
   - intraday : **0.298** [0.2336 ; 0.3691] _(largeur 13.5 pt, n_eff 173.1)_
   - swing : **0.356** [0.3069 ; 0.4075] _(largeur 10.1 pt, n_eff 345.8)_
   - deep : **0.3419** [0.2934 ; 0.393] _(largeur 10.0 pt, n_eff 345.8)_
- **VaR/CVaR à 1 j (fenêtre adaptative, 420 séances)** : VaR **-7.36 %** | CVaR **-13.28 %** | vol 6.69 %/j
   - _fenêtre arrêtée : rupture de regime a 480 seances en arriere (volatilite 4.29 % contre 7.31 % aujourd'hui, rapport 0.59)_
   - _C'est CETTE fenêtre qu'il faut utiliser pour dimensionner : ni l'année civile (arbitraire) ni l'historique complet (qui mélange des régimes sans rapport)._
- 5 jours **mesuré** : VaR -15.82 % vs -14.46 % si l'on extrapolait par √5 _(rapport 1.094 ; < 1 = le √5 surestime)_
- **β de baisse : 1.2731** (β de hausse 1.0144, asymétrie 1.255) vs FCHI — 622 séances de repli, historique complet
   - ⚠ le β de baisse récent vaut 1.923× celui de l'historique complet : la sensibilité du titre au marché a changé.


## Echelle Warden — OU poser le stop

- **Verdict : AUCUN couple (stop, cible) ne tient les contraintes. Ce n'est pas un defaut du calcul : la structure est trop loin sous le spot pour qu'un stop structurel soit rentable a ces cibles. Le levier de fond n'est PAS la distance du stop mais la TAILLE de la ligne — voir `min_target_for_rr` pour savoir a partir de quelle cible chaque stop redeviendrait defendable. **MAIS ON POSE QUAND MEME** : `best_effort` porte le moins mauvais couple, non conforme et marque comme tel. Laisser la ligne NUE est pire — rien n'y coupe la baisse avant la perte du notionnel investi ; un stop ne borne pas la perte (un gap l'execute sous son seuil), il la limite en esperance.**
- **Couple retenu** : stop 18.695 sur atr_grid (0.25 ATR, 2.12 %) — p(stop avant cible) 0.8722 [0.83 ; 0.90], R/R 11.184, perte reelle 2.647 % (gap inclus), CVaR 11.309 %, EV 0.1845 % — **NON CONFORME (best_effort — proposition de derniere main)**
   - severite des violations : 1.2187 (somme des depassements RELATIFS a chaque seuil ; c'est elle qui a departage, l'esperance ne tranchant qu'a severites egales)
   - viole : cible atteinte seulement 6.4 % du temps (< 15 %) meme a 10 seances : le R/R de 11.18 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
   - viole : p_stop_first 0.872, borne haute 0.904 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
- Budget de queue : **12.0 %** du notionnel (temoin fige) — ⚠ le budget DERIVE a bien ete calcule, et **il ne differencie plus rien** : 19 des 22 lignes protegeables butent sur une borne. Il est donc CITE mais ne dimensionne pas — une mesure inutilisable ne dimensionne jamais.
   - le noyau permanent preleve 19.5 % de la queue et il ne reste que 184.47 EUR a partager. Prix du risque 0.052 : chaque ligne devrait ramener sa perte de queue a ce multiple — autant dire que c'est hors d'atteinte.
   - **Le geste n'est pas de resserrer les stops, c'est de reduire la TAILLE.** Proposer des stops tres serres ici reviendrait a s'appuyer sur un chiffre qui dit precisement que le probleme est ailleurs.
- Candidats (la structure propose, la statistique elimine) :
   - 🔴 support a 0.75 ATR (stop 9.195 %) — p(stop avant cible) 0.5082 [0.46 ; 0.56], R/R 2.454, perte reelle 12.063 % (gap inclus), EV 0.329 % — **REFUSE**
      - refuse : p_stop_first 0.508, borne haute 0.561 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.45 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 31.45 % > budget 12.00 %
      - ⚠ support DETECTE a 0.75 ATR du spot — compartiment <1, mesure a 49.9 % de casse (IC clusterise [0.467 ; 0.532] sur 1186 touches, registre point-in-time). C'est un pile ou face : l'ancrage n'apporte rien de plus qu'une distance arbitraire et rapproche le stop du bruit. Si c'est le seul disponible, la ligne n'est pas ancrable et le levier redevient la TAILLE.
   - ⚪ atr_based a 1.5 ATR (stop 12.723 %) — p(stop avant cible) 0.3596 [0.31 ; 0.41], R/R 1.747, perte reelle 16.944 % (gap inclus), EV 0.8723 % — **REFUSE**
      - refuse : R/R 1.75 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 35.03 % > budget 12.00 %
   - 🟢 support a 1.51 ATR (stop 15.635 %) — p(stop avant cible) 0.2912 [0.25 ; 0.34], R/R 1.468, perte reelle 20.169 % (gap inclus), EV 0.978 % — **REFUSE**
      - refuse : R/R 1.47 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 35.03 % > budget 12.00 %
   - 🟢 support a 3.43 ATR (stop 31.917 %) — p(stop avant cible) 0.1042 [0.08 ; 0.14], R/R 0.664, perte reelle 44.613 % (gap inclus), EV 0.8374 % — **REFUSE**
      - refuse : R/R 0.66 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 56.21 % > budget 12.00 %
   - ⚪ atr_grid a 0.25 ATR (stop 2.12 %) — p(stop avant cible) 0.8722 [0.83 ; 0.90], R/R 11.184, perte reelle 2.647 % (gap inclus), EV 0.1845 % — **REFUSE**
      - refuse : cible atteinte seulement 6.4 % du temps (< 15 %) meme a 10 seances : le R/R de 11.18 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.872, borne haute 0.904 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
   - ⚪ atr_grid a 0.5 ATR (stop 4.241 %) — p(stop avant cible) 0.7732 [0.73 ; 0.81], R/R 5.337, perte reelle 5.547 % (gap inclus), EV -0.3072 % — **REFUSE**
      - refuse : cible atteinte seulement 10.2 % du temps (< 15 %) meme a 10 seances : le R/R de 5.34 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.773, borne haute 0.815 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : CVaR 95 % 23.34 % > budget 12.00 %
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.31 %) : P(cible) 10.2 % x 29.60 % + P(rien) 12.4 % x 7.66 % ne couvrent pas P(stop) 77.3 % x 5.55 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 1.25 ATR (stop 10.602 %) — p(stop avant cible) 0.4418 [0.39 ; 0.49], R/R 2.145, perte reelle 13.804 % (gap inclus), EV 0.7657 % — **REFUSE**
      - refuse : R/R 2.14 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 31.89 % > budget 12.00 %
   - ⚪ atr_grid a 2.0 ATR (stop 16.963 %) — p(stop avant cible) 0.2665 [0.22 ; 0.31], R/R 1.361, perte reelle 21.757 % (gap inclus), EV 1.0912 % — **REFUSE**
      - refuse : R/R 1.36 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 36.17 % > budget 12.00 %
   - ⚪ atr_grid a 2.25 ATR (stop 19.084 %) — p(stop avant cible) 0.2214 [0.18 ; 0.27], R/R 1.183, perte reelle 25.029 % (gap inclus), EV 1.2457 % — **REFUSE**
      - refuse : R/R 1.18 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.65 % > budget 12.00 %
   - ⚪ atr_grid a 2.5 ATR (stop 21.204 %) — p(stop avant cible) 0.1797 [0.14 ; 0.22], R/R 1.083, perte reelle 27.339 % (gap inclus), EV 1.5494 % — **REFUSE**
      - refuse : R/R 1.08 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.65 % > budget 12.00 %
   - ⚪ atr_grid a 2.75 ATR (stop 23.325 %) — p(stop avant cible) 0.1489 [0.11 ; 0.19], R/R 1.005, perte reelle 29.457 % (gap inclus), EV 1.7713 % — **REFUSE**
      - refuse : R/R 1.00 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.65 % > budget 12.00 %
   - ⚪ atr_grid a 3.0 ATR (stop 25.445 %) — p(stop avant cible) 0.1417 [0.11 ; 0.18], R/R 0.965, perte reelle 30.679 % (gap inclus), EV 1.687 % — **REFUSE**
      - refuse : R/R 0.96 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 39.65 % > budget 12.00 %
   - ⚪ atr_grid a 4.0 ATR (stop 33.927 %) — p(stop avant cible) 0.0944 [0.07 ; 0.13], R/R 0.595, perte reelle 49.793 % (gap inclus), EV 0.5467 % — **REFUSE**
      - refuse : R/R 0.59 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.74 % > budget 12.00 %
   - ⚪ atr_grid a 4.5 ATR (stop 38.168 %) — p(stop avant cible) 0.0798 [0.05 ; 0.11], R/R 0.557, perte reelle 53.186 % (gap inclus), EV 0.8481 % — **REFUSE**
      - refuse : R/R 0.56 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.74 % > budget 12.00 %
   - ⚪ atr_grid a 5.0 ATR (stop 42.408 %) — p(stop avant cible) 0.0737 [0.05 ; 0.10], R/R 0.54, perte reelle 54.828 % (gap inclus), EV 1.0282 % — **REFUSE**
      - refuse : R/R 0.54 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 59.74 % > budget 12.00 %
   - ⚪ atr_grid a 5.5 ATR (stop 46.649 %) — p(stop avant cible) 0.0677 [0.04 ; 0.10], R/R 0.52, perte reelle 56.964 % (gap inclus), EV 0.9848 % — **REFUSE**
      - refuse : R/R 0.52 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 60.43 % > budget 12.00 %
   - ⚪ atr_grid a 6.0 ATR (stop 50.89 %) — p(stop avant cible) 0.0626 [0.04 ; 0.09], R/R 0.49, perte reelle 60.378 % (gap inclus), EV 1.019 % — **REFUSE**
      - refuse : R/R 0.49 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 62.53 % > budget 12.00 %
   - ⚪ atr_grid a 6.5 ATR (stop 55.131 %) — p(stop avant cible) 0.0599 [0.04 ; 0.09], R/R 0.471, perte reelle 62.826 % (gap inclus), EV 0.8896 % — **REFUSE**
      - refuse : R/R 0.47 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 63.16 % > budget 12.00 %
   - ⚪ atr_grid a 7.0 ATR (stop 59.372 %) — p(stop avant cible) 0.0599 [0.04 ; 0.09], R/R 0.471, perte reelle 62.826 % (gap inclus), EV 0.8896 % — **REFUSE**
      - refuse : R/R 0.47 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 63.16 % > budget 12.00 %
   - ⚪ atr_grid a 7.5 ATR (stop 63.613 %) — p(stop avant cible) 0.0351 [0.02 ; 0.06], R/R 0.462, perte reelle 64.07 % (gap inclus), EV 1.3991 % — **REFUSE**
      - refuse : R/R 0.46 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 58.67 % > budget 12.00 %
   - ⚪ atr_grid a 8.0 ATR (stop 67.853 %) — p(stop avant cible) 0.0085 [0.00 ; 0.02], R/R 0.436, perte reelle 67.853 % (gap inclus), EV 2.046 % — **REFUSE**
      - refuse : R/R 0.44 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 46.98 % > budget 12.00 %
- ⚠ **Un ancrage marque `faible` est un support DETECTE a moins de 1 ATR du spot : mesure a 51 % de casse (pile ou face, IC clusterise [0,474 ; 0,545]) contre ~35 % au-dela. Il est GARDE comme candidat, jamais refuse en silence — mais si c est le seul disponible, la ligne n est pas ancrable et le levier redevient la TAILLE.**
- ⚠ `anchor_quality: non mesure` ne veut PAS dire mauvais : la mesure porte sur les supports DETECTES, pas sur un multiple d ATR ni sur un bas de canal.


## Distances ATR x horizon — p(touche) a 1 / 5 / 20 seances

- Reference : spot 19.1, ATR14 1.62 (8.482 % du cours). **Les prix ci-dessous sont ancres sur ce spot de cloture : les REANCRER sur le prix vivant avant de poser.**
- **Horizon = consigne operateur.** intraday -> 1 seance ; SANS PRECISION -> swing, 5 seances ; positionnel/long -> 20.
- **Bornes appliquees d'office par le calculateur** : aucune tranche touchee plus de **45.0 %** du temps a l'horizon retenu ; aucune sous le **bruit journalier** du titre (0.393 ATR = 3.333 % du cours, soit l'excursion adverse mediane d'une seance) ; deux tranches jamais separees par moins que ce bruit. Ce sont des DEFAUTS DU MODULE : ils cedent avant toute consigne, et le rapport le dit.

| distance | % du cours | prix (spot ref) | p(touche) 1s | p(touche) 2s | p(touche) 3s | p(touche) 5s | p(touche) 10s | p(touche) 20s |
|---|---|---|---|---|---|---|---|---|
| 0.05 ATR | 0.424 % | 19.019 | 87.65 % | 90.97 % | 93.12 % | 94.69 % | 95.75 % | 97.2 % |
| 0.1 ATR | 0.848 % | 18.938 | 82.84 % | 87.24 % | 90.28 % | 92.22 % | 94.16 % | 96.2 % |
| 0.15 ATR | 1.272 % | 18.857 | 78.43 % | 83.42 % | 87.13 % | 88.98 % | 92.19 % | 95.1 % |
| 0.2 ATR | 1.696 % | 18.776 | 72.45 % | 79.2 % | 83.2 % | 85.83 % | 89.81 % | 93.01 % |
| 0.25 ATR | 2.12 % | 18.695 | 65.88 % | 74.48 % | 79.08 % | 82.58 % | 87.64 % | 91.41 % |
| 0.35 ATR | 2.969 % | 18.533 | 54.02 % | 65.06 % | 70.83 % | 75.69 % | 82.69 % | 87.91 % |
| 0.5 ATR | 4.241 % | 18.29 | 40.0 % | 53.29 % | 61.79 % | 68.9 % | 78.24 % | 85.41 % |
| 0.75 ATR | 6.361 % | 17.885 | 22.06 % | 37.29 % | 46.66 % | 55.51 % | 67.66 % | 77.02 % |
| 1.0 ATR | 8.482 % | 17.48 | 12.45 % | 24.73 % | 33.5 % | 44.09 % | 57.76 % | 69.43 % |
| 1.25 ATR | 10.602 % | 17.075 | 7.25 % | 17.66 % | 24.66 % | 36.42 % | 50.74 % | 63.24 % |
| 1.5 ATR | 12.723 % | 16.67 | 3.63 % | 11.38 % | 17.39 % | 28.74 % | 43.52 % | 56.64 % |
| 2.0 ATR | 16.963 % | 15.86 | 0.88 % | 5.2 % | 9.63 % | 16.83 % | 31.55 % | 45.05 % |
| 2.5 ATR | 21.204 % | 15.05 | 0.1 % | 2.26 % | 4.72 % | 9.84 % | 21.46 % | 35.06 % |
| 3.0 ATR | 25.445 % | 14.24 | 0.1 % | 1.08 % | 2.55 % | 6.79 % | 15.23 % | 27.27 % |
| 4.0 ATR | 33.927 % | 12.62 | 0.0 % | 0.79 % | 1.47 % | 2.95 % | 8.7 % | 18.28 % |
| 6.0 ATR | 50.89 % | 9.38 | 0.0 % | 0.0 % | 0.29 % | 0.79 % | 2.97 % | 9.79 % |

**A quelle distance poser pour n'etre sorti que p % du temps** (lecture INVERSE — c'est elle qui sert a arbitrer) :

| horizon | p=75 % | p=50 % | p=45 % | p=33 % | p=25 % | p=20 % | p=10 % | p=5 % |
|---|---|---|---|---|---|---|---|---|
| **1 s.** | 0.18 ATR | 0.39 ATR | 0.45 ATR | 0.60 ATR | 0.71 ATR | 0.80 ATR | 1.12 ATR | 1.41 ATR |
| **2 s.** | 0.24 ATR | 0.55 ATR | 0.63 ATR | 0.83 ATR | 0.99 ATR | 1.17 ATR | 1.61 ATR | 2.03 ATR |
| **3 s.** | 0.30 ATR | 0.69 ATR | 0.78 ATR | 1.01 ATR | 1.24 ATR | 1.41 ATR | 1.98 ATR | 2.47 ATR |
| **5 s.** | 0.36 ATR | 0.87 ATR | 0.98 ATR | 1.36 ATR | 1.66 ATR | 1.87 ATR | 2.49 ATR | 3.47 ATR |
| **10 s.** | 0.58 ATR | 1.28 ATR | 1.45 ATR | 1.94 ATR | 2.33 ATR | 2.62 ATR | 3.80 ATR | 5.29 ATR |
| **20 s.** | 0.82 ATR | 1.79 ATR | 2.00 ATR | 2.63 ATR | 3.25 ATR | 3.81 ATR | 5.95 ATR | hors grille |

**Distance optimale par horizon** (plage utile mesuree, puis meilleur point unique de cette plage) :
- **1 seance(s)** : plage utile 0.447–0.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.5 ATR (4.241 %, prix 18.29), p(touche) 40.0 % (en stress 82.35 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ✅ optimum identifie (77.8 % des re-echantillons)
- **2 seance(s)** : plage utile VIDE (borne basse 0.63 ATR au-dessus du haut de la grille, 0.5 ATR) _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum — ATR (— %, prix —), p(touche) — % (en stress — %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 33.2 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **3 seance(s)** : plage utile 0.782–1.0 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (8.482 %, prix 17.4799), p(touche) 33.5 % (en stress 87.25 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 26.4 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **5 seance(s)** : plage utile 0.98–1.25 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (8.482 %, prix 17.4799), p(touche) 44.09 % (en stress 95.1 %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 30.0 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **10 seance(s)** : plage utile 1.449–1.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.5 ATR (12.723 %, prix 16.6699), p(touche) 43.52 % (en stress 96.08 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 34.2 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **20 seance(s)** : plage utile VIDE (borne basse 2.003 ATR au-dessus du haut de la grille, 2.0 ATR) _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum — ATR (— %, prix —), p(touche) — % (en stress — %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 37.9 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.

- p(touche) = part des fenetres de N seances ou le prix est venu chercher un stop pose a cette distance SOUS le prix d'entree de la fenetre. Mesure sur les barres reelles du titre, pas modelisee.

- **Ce que la mesure permet** : CE QUE LA MESURE PERMET, ET CE QU'ELLE NE PERMET PAS. Un bootstrap par blocs (800 re-echantillons, blocs de 20 seances) demande si l'optimum de croissance survit au re-echantillonnage. Resultat du 26/08 : A 1 SEANCE, NON — sur RHM le vainqueur ne gagne que 45,8 % des re-echantillons, sur MSTR 31,6 %. Il n'existe donc PAS d'arbitrage purement calculatoire de la distance intraday : le rendement ne distingue pas les distances proches. C'est un resultat, pas une lacune — il dit que d'autres criteres (tolerance de sortie via `inverse_by_horizon`, niveau structurel, marge) peuvent trancher SANS RIEN COUTER en rendement mesure. A 5 et 20 seances sur RHM l'optimum EST identifie, et il est au maximum de la grille : le rendement pur veut le stop le plus large, et ce qui l'en empeche est le PORTEFEUILLE (cash rendu, marge), pas la ligne.
- **Comment choisir** : LE CHOIX DE LA DISTANCE EST UN ARBITRAGE, PAS UNE LECTURE. 1) L'horizon vient de la consigne. 2) Fixer une TOLERANCE DE SORTIE — combien de fois sur dix accepte-t-on d'etre stoppe a cet horizon ? 3) Lire `inverse_by_horizon[<H>].p<XX>` : c'est la distance qui realise cette tolerance SUR CE TITRE. 4) Croiser avec la plage utile (`optimal_by_horizon[<H>].range_atr`) et avec `ordinary_pct`, qui dit ce que la distance rapporte. 5) Si `best_is_corner` est vrai, ne PAS citer `best_atr` comme un optimum : l'objectif est monotone, il n'y a pas de point interieur, et c'est la tolerance qui doit trancher. 6) Annoncer la distance retenue AVEC sa p(touche) : c'est le seul chiffre qui permet a l'operateur de contester le choix.


## Edge, scénarios & sizing

- Calibration des probas : _probas brutes, non calibrées · n=0_
- Régime probabiliste (posterior HMM, intraday) : bull 26.7 | bear 5.0 | side 68.3  _(probas d'ÉTAT de régime, bornées [5,85]% ; ≠ Monte-Carlo de l'EV ci-dessus)_
- Sizing : notional réel 153.0 (= 8 part(s) × prix) · cible 160.0


## Microstructure intraday (5 s réel · 125 séances)

- **First-passage & EV RÉELS par horizon** _(vérité terrain 5 s, **pondérés par récence** demi-vie ≈120.0 séances → régime des ~2-3 dernières semaines dominant ; entrée au DIP ; n_eff = échantillon effectif ; à comparer à l'EV GBM — le GBM tend à sur-estimer)_ :
  - **intraday** (entrée dip −1.602% → cible +8.837% / stop −4.419%, p_fill 72%, n_eff≈76.6) : P(cible|rempli) **6%** · **EV/risk -0.109** (×p_fill ; si rempli -0.67% du capital)
  - **swing** (entrée dip −3.508% → cible +10.999% / stop −8.79%, p_fill 57%, n_eff≈65.7) : P(cible|rempli) **29%** · **EV/risk -0.075** (×p_fill ; si rempli -1.16% du capital)
  - **deep** (entrée dip −5.427% → cible +26.43% / stop −13.453%, p_fill 56%, n_eff≈62.9) : P(cible|rempli) **12%** · **EV/risk -0.049** (×p_fill ; si rempli -1.19% du capital)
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

- **Verdict timing** : loin du support — entrée non optimale (chasing)
- Proximité zone : 0.0/2 | R/R T1 : 0.5 | extension : normal
_Le timing n'entre PAS dans le score de santé : un actif sain peut afficher un timing d'entrée défavorable (et inversement)._


## Positioning & factor

**Factor** : R² 0.29 · part idiosyncratique 0.7
**Short/Insider** : SI —% | insider — | verdict neutral
**Options** : indisponible


## Event risk & invalidation

**Gate event par horizon** _(gel = ne pas ouvrir un plan qui couvrirait l'event)_ :
- **intraday** : 🟢 LIVE
- **swing** : ❄️ GELÉ jusqu'au 2026-12-17 — ECB Monetary Policy Decision (J-2 sess · macro taux)
- **deep** : ❄️ GELÉ jusqu'au 2026-12-17 — ECB Monetary Policy Decision (J-2 sess · macro taux)


## Indicateurs (résumé)

- **RSI** : 69.1  _(momentum haussier)_
- **ADX** : 14.2  _(pas de tendance nette)_
- **MACD** : hist 0.382  _(pas de croisement recent)_
- **BB** : %B 0.64 · largeur 49.0%
- **ATR** : 1.62 (24.0e pct 1a)  _(volatilite basse)_
- **OBV/CMF** : OBV falling · CMF -0.105  _(distribution)_
- **Vol ratio** : 0.33  _(volume atone)_
- **Choppiness** : 39.0  _(transition)_
- **MA** : MA20 17.91 · MA50 21.03 · MA200 29.64  _(prix > MA20)_
- **Dist MA** : MA20 +6.7% · MA50 -9.2% · MA200 -35.5%


---

_Bulletin compact généré depuis `<TICKER>_report_data.json` (840311 bytes source)._  
_Sans overlay Claude — fallback narratif pipeline baseline (à reviser pour enrichissement)._
