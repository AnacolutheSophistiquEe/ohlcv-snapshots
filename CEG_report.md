# CEG

**Generated** : 2026-12-31T01:29:37.849606+00:00  
**Couverture** : bulletin complet  
**Santé technique** : 8/10 — **Rating** : Pass  
_(score = santé technique durable ; le rating = tradabilité/EV. Timing d'entrée distinct ci-dessous — audit §A3.)_  
**Subtitle** : indeterminate · volatilite low · $270.92  

> ⛔ **STAND-DOWN** — ENTRÉE RAREMENT ATTEINTE : l'entrée du plan est touchée dans 9/121 fenêtres (p_fill pondéré 7 %) — plan quasi jamais exécutable tel que construit ; EV conditionnelle non estimable  
> ↳ spot $270.92 (+7.8% vs entrée) · entrée $251.24 · stop $240.37 · T1 $272.99 · R/R 2.0  
> ↳ ¼-Kelly 0.0 · _first-passage empirique daily (historique réel, n≈214) · non recalibrée track-record (n=0)_  

> ⚠ **QA flags (1, dont 0 high)** — champs SUSPECTS (la section data fraîche prime) :
>   - **[MEDIUM]** §12 Options — Max-pain gap affiché -7.7 % ≠ (strike 257.5 − spot 270.92)/spot = -5.0 %. Probable spot d'options périmé vs spot courant.


## Régime & alignement multi-TF

- **Daily** : range (trend-range)  
- **H4** : down | **H1** : down  
- **Flag multi-TF** : mixed (score 1)


## ⚠ Contradictions techniques

- 🟠 **Tendance en transition (ADX / Choppiness)** — ADX 16.2 < 20 (tendance pas encore confirmée) alors que Choppiness 32.7 < 38 (marché déjà directionnel) — les deux jauges ne pointent pas au même stade.
  - _Le plus probable — DÉBUT de tendance : la Choppiness réagit plus vite que l'ADX (lissé Wilder, qui retarde) ; le prix progresse déjà en ligne mais l'ADX n'a pas franchi 20 → tendance jeune qui accélère, surveiller le passage ADX > 20/25 pour confirmation._
  - _Tendance lente / peu volatile : mouvement net mais de faible amplitude par barre → ADX bas (DI spread modeste) bien que la direction soit claire (Choppiness basse)._
  - _Vraie incohérence (rare) : ADX et Choppiness calculés sur des fenêtres ou des données décalées rendraient la comparaison invalide — ici les deux sont en daily 14 périodes, donc comparables._


## Lecture chartiste

Plan privilegie B (swing), composite 8/10, conviction 'Pass'.


## Plans d'achat — Swing / Deep (methode v4)

_Cloture 2026-12-30 : 270.92 · ATR Wilder 10.26 (3.79 %)_
- **Swing** : plage **256.58 → 248.98** (-5.29 % a -8.1 % sous la cloture, 0.74 ATR) — touchee 50 % → 30 % du temps en 10 seances ; supports reels dans la plage : 255.32-259.88 (B) ; 248.0-250.17 (C). stop INDICATIF 236.73 (-4.92 % sous le bas ; sous le support 241.86-246.82 (- 0,5 ATR)).
- **Deep** : plage **248.98 → 230.37** (-8.1 % a -14.97 % sous la cloture, 1.81 ATR) — touchee 44 % → 15 % du temps en 20 seances ; supports reels dans la plage : 248.0-250.17 (C) ; 241.86-246.82 (B) ; 235.84-239.77 (C) ; 227.93-232.43 (A). stop INDICATIF 215.99 (-6.24 % sous le bas ; sous le support 221.12-225.43 (- 0,5 ATR)).
- ACHAT PAS CHER : inactif (1.23 ATR sous le plus haut 20 s., RSI(2) 19.2 ; seuils 4,7 ATR, ou RSI(2) < 10 et 3 ATR).
- Supports reels sous le cours (pour le Warden) : 255.32-259.88 (B, -4.08 %) ; 248.0-250.17 (C, -7.66 %) ; 241.86-246.82 (B, -8.89 %) ; 235.84-239.77 (C, -11.5 %) ; 227.93-232.43 (A, -14.21 %) ; 221.12-225.43 (A, -16.79 %)
- Resistances reelles au-dessus : 275.57-279.67 (A, 1.71 %) ; 281.29-286.12 (A, 3.83 %) ; 291.08-293.64 (A, 7.44 %) ; 298.88-302.62 (A, 10.32 %)
- _Swing et Deep sont des PLAGES d'achat contigues (decote croissante) : il n'y a pas de point optimal, la profondeur fait l'avantage (rejeu 2001-2026), pas l'emplacement exact d'un niveau ; le stop est INDICATIF, le Warden decide ; le signal ACHAT PAS CHER est le seul avantage prouve contre un achat au hasard._


## Risque mesuré — ce qui borne (et ce qui ne borne pas) la perte

- 🟠 **Régime de gap : intermediaire** — p_breach(-3 %)=2.02 % — entre les deux regimes ; ni queue pure ni franchissement ordinaire
- **Au stop du plan (11.28 %)** : le gap seul le franchit 0.081 % des séances (1 fois sur 1241).
   - exécution **4.544 pt plus bas** dans le cas TYPIQUE (médiane), 4.544 au p90, **4.544 au pire**
   - perte réelle **15.824 %** en moyenne _(tirée par la queue)_, jusqu'à **15.824 %** — au lieu des 11.28 % annoncés par la distance
   - coût AMORTI sur toutes les séances : 0.0037 % _(ce que le gap coûte en moyenne, pas ce qu'il coûte le jour où il frappe)_
   - ⚠ seulement 1 franchissement(s) observé(s) : montants indicatifs, pas des espérances fiables. La médiane résiste mieux que la moyenne à un si petit nombre.
- Chocs d'ouverture : p05 -1.889 % | p01 -4.439 % | pire -15.824 % _(sur 1241 séances)_
- **P(stop avant cible)** _(source : daily, 1242 séances — à préférer au 5 s sur swing et deep, où celui-ci ne dispose que d'une trentaine d'observations effectives)_ :
   - intraday : **0.0049** [0.0004 ; 0.025] _(largeur 2.5 pt, n_eff 173.1)_
   - swing : **0.5094** [0.4568 ; 0.5618] _(largeur 10.5 pt, n_eff 345.7)_
   - deep : **0.5195** [0.4669 ; 0.5718] _(largeur 10.5 pt, n_eff 345.7)_
- ⚠ 5 s / intraday : probabilite(s) EXACTEMENT nulle(s) : p_target_first, p_stop_first. Ce n'est PAS « jamais » — c'est « aucune occurrence sur 16.9 observations effectives », dont la borne haute a 95 % vaut environ 17.7 %.
- ⚠ **5 s — échantillon insuffisant sur : intraday (13.6 pt).** Ces chiffres peuvent être CITÉS, jamais servir à dimensionner ni à arbitrer entre deux plans.
- **VaR/CVaR à 1 j (fenêtre adaptative, 480 séances)** : VaR **-5.09 %** | CVaR **-7.3 %** | vol 3.22 %/j
   - _fenêtre arrêtée : rupture de regime a 540 seances en arriere (volatilite 5.57 % contre 3.16 % aujourd'hui, rapport 1.76)_
   - _C'est CETTE fenêtre qu'il faut utiliser pour dimensionner : ni l'année civile (arbitraire) ni l'historique complet (qui mélange des régimes sans rapport)._
- 5 jours **mesuré** : VaR -10.18 % vs -9.83 % si l'on extrapolait par √5 _(rapport 1.035 ; < 1 = le √5 surestime)_
- **β de baisse : 1.1652** (β de hausse 1.215, asymétrie 0.959) vs SPY — 577 séances de repli, historique complet
   - ⚠ le β de baisse récent vaut 0.704× celui de l'historique complet : la sensibilité du titre au marché a changé.


## Echelle Warden — OU poser le stop

- **Verdict : AUCUN couple (stop, cible) ne tient les contraintes. Ce n'est pas un defaut du calcul : la structure est trop loin sous le spot pour qu'un stop structurel soit rentable a ces cibles. Le levier de fond n'est PAS la distance du stop mais la TAILLE de la ligne — voir `min_target_for_rr` pour savoir a partir de quelle cible chaque stop redeviendrait defendable. **MAIS ON POSE QUAND MEME** : `best_effort` porte le moins mauvais couple, non conforme et marque comme tel. Laisser la ligne NUE est pire — rien n'y coupe la baisse avant la perte du notionnel investi ; un stop ne borne pas la perte (un gap l'execute sous son seuil), il la limite en esperance.**
- **Couple retenu** : stop 263.5415 sur atr_grid (0.75 ATR, 2.723 %) — p(stop avant cible) 0.7546 [0.71 ; 0.80], R/R 3.072, perte reelle 2.891 % (gap inclus), CVaR 4.739 %, EV -0.3314 % — **NON CONFORME (best_effort — proposition de derniere main)**
   - severite des violations : 0.4504 (somme des depassements RELATIFS a chaque seuil ; c'est elle qui a departage, l'esperance ne tranchant qu'a severites egales)
   - viole : p_stop_first 0.755, borne haute 0.798 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
- Budget de queue : **12.0 %** du notionnel (temoin fige) — ⚠ le budget DERIVE a bien ete calcule, et **il ne differencie plus rien** : 23 des 23 lignes protegeables butent sur une borne. Il est donc CITE mais ne dimensionne pas — une mesure inutilisable ne dimensionne jamais.
   - le noyau permanent preleve 19.8 % de la queue et il ne reste que -140.72 EUR a partager. Prix du risque -0.03 : chaque ligne devrait ramener sa perte de queue a ce multiple — autant dire que c'est hors d'atteinte.
   - **Le geste n'est pas de resserrer les stops, c'est de reduire la TAILLE.** Proposer des stops tres serres ici reviendrait a s'appuyer sur un chiffre qui dit precisement que le probleme est ailleurs.
- Candidats (la structure propose, la statistique elimine) :
   - ⚪ atr_based a 1.5 ATR (stop 5.447 %) — p(stop avant cible) 0.5849 [0.53 ; 0.64], R/R 1.593, perte reelle 5.577 % (gap inclus), EV -0.5883 % — **REFUSE**
      - refuse : p_stop_first 0.585, borne haute 0.636 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 1.59 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.59 %) : P(cible) 27.2 % x 8.88 % + P(rien) 14.3 % x 1.79 % ne couvrent pas P(stop) 58.5 % x 5.58 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ swing_based a 4.82 ATR (stop 19.997 %) — p(stop avant cible) 0.0128 [0.00 ; 0.03], R/R 0.441, perte reelle 20.134 % (gap inclus), EV 0.3947 % — **REFUSE**
      - refuse : R/R 0.44 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 17.15 % > budget 12.00 %
   - ⚪ atr_grid a 0.25 ATR (stop 0.908 %) — p(stop avant cible) 0.9152 [0.88 ; 0.94], R/R 8.758, perte reelle 1.014 % (gap inclus), EV -0.2194 % — **REFUSE**
      - refuse : cible atteinte seulement 7.5 % du temps (< 15 %) meme a 10 seances : le R/R de 8.76 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.915, borne haute 0.941 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.22 %) : P(cible) 7.5 % x 8.88 % + P(rien) 1.0 % x 4.39 % ne couvrent pas P(stop) 91.5 % x 1.01 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 0.5 ATR (stop 1.816 %) — p(stop avant cible) 0.831 [0.79 ; 0.87], R/R 4.505, perte reelle 1.971 % (gap inclus), EV -0.2924 % — **REFUSE**
      - refuse : cible atteinte seulement 13.7 % du temps (< 15 %) meme a 10 seances : le R/R de 4.51 est un rapport de distances, pas une esperance — viser si loin revient a n'avoir pas de cible
      - refuse : p_stop_first 0.831, borne haute 0.868 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.29 %) : P(cible) 13.7 % x 8.88 % + P(rien) 3.2 % x 3.97 % ne couvrent pas P(stop) 83.1 % x 1.97 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 0.75 ATR (stop 2.723 %) — p(stop avant cible) 0.7546 [0.71 ; 0.80], R/R 3.072, perte reelle 2.891 % (gap inclus), EV -0.3314 % — **REFUSE**
      - refuse : p_stop_first 0.755, borne haute 0.798 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.33 %) : P(cible) 18.6 % x 8.88 % + P(rien) 5.9 % x 3.29 % ne couvrent pas P(stop) 75.5 % x 2.89 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 1.0 ATR (stop 3.631 %) — p(stop avant cible) 0.7053 [0.66 ; 0.75], R/R 2.331, perte reelle 3.811 % (gap inclus), EV -0.6165 % — **REFUSE**
      - refuse : p_stop_first 0.705, borne haute 0.751 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 2.33 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.62 %) : P(cible) 20.8 % x 8.88 % + P(rien) 8.6 % x 2.56 % ne couvrent pas P(stop) 70.5 % x 3.81 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 1.25 ATR (stop 4.539 %) — p(stop avant cible) 0.6572 [0.61 ; 0.71], R/R 1.896, perte reelle 4.684 % (gap inclus), EV -0.7091 % — **REFUSE**
      - refuse : p_stop_first 0.657, borne haute 0.706 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 1.90 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.71 %) : P(cible) 23.8 % x 8.88 % + P(rien) 10.5 % x 2.46 % ne couvrent pas P(stop) 65.7 % x 4.68 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 1.75 ATR (stop 6.355 %) — p(stop avant cible) 0.5046 [0.45 ; 0.56], R/R 1.369, perte reelle 6.488 % (gap inclus), EV -0.3041 % — **REFUSE**
      - refuse : p_stop_first 0.505, borne haute 0.557 > plafond 0.55 (le veto porte sur la BORNE, pas sur le point : un seuil applique a l'estimation serait aleatoire pres de la frontiere)
      - refuse : R/R 1.37 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.30 %) : P(cible) 30.7 % x 8.88 % + P(rien) 18.8 % x 1.28 % ne couvrent pas P(stop) 50.5 % x 6.49 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 2.0 ATR (stop 7.263 %) — p(stop avant cible) 0.438 [0.39 ; 0.49], R/R 1.198, perte reelle 7.412 % (gap inclus), EV -0.1491 % — **REFUSE**
      - refuse : R/R 1.20 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.15 %) : P(cible) 32.6 % x 8.88 % + P(rien) 23.5 % x 0.84 % ne couvrent pas P(stop) 43.8 % x 7.41 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 2.25 ATR (stop 8.17 %) — p(stop avant cible) 0.3949 [0.34 ; 0.45], R/R 1.074, perte reelle 8.271 % (gap inclus), EV -0.1736 % — **REFUSE**
      - refuse : R/R 1.07 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.17 %) : P(cible) 33.3 % x 8.88 % + P(rien) 27.2 % x 0.48 % ne couvrent pas P(stop) 39.5 % x 8.27 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 2.5 ATR (stop 9.078 %) — p(stop avant cible) 0.3681 [0.32 ; 0.42], R/R 0.969, perte reelle 9.165 % (gap inclus), EV -0.3583 % — **REFUSE**
      - refuse : R/R 0.97 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.36 %) : P(cible) 33.5 % x 8.88 % + P(rien) 29.7 % x 0.14 % ne couvrent pas P(stop) 36.8 % x 9.17 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 2.75 ATR (stop 9.986 %) — p(stop avant cible) 0.3348 [0.29 ; 0.39], R/R 0.883, perte reelle 10.054 % (gap inclus), EV -0.4386 % — **REFUSE**
      - refuse : R/R 0.88 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.44 %) : P(cible) 33.7 % x 8.88 % + P(rien) 32.8 % x -0.20 % ne couvrent pas P(stop) 33.5 % x 10.05 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 3.0 ATR (stop 10.894 %) — p(stop avant cible) 0.2786 [0.23 ; 0.33], R/R 0.811, perte reelle 10.958 % (gap inclus), EV -0.3052 % — **REFUSE**
      - refuse : R/R 0.81 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - 🚩 **LIGNE_EV_NEGATIVE** — le meilleur bracket disponible perd de l'argent en esperance (-0.31 %) : P(cible) 34.0 % x 8.88 % + P(rien) 38.2 % x -0.70 % ne couvrent pas P(stop) 27.9 % x 10.96 %.
        -> ligne DETENUE : l'alternative dominante n'est pas un autre stop mais la REDUCTION ou la CLOTURE de la ligne, a remonter a l'etage portefeuille, pas a traiter en assouplissant les contraintes. Ligne NON detenue : ne pas l'ouvrir sur ce couple stop / cible a cet horizon.
   - ⚪ atr_grid a 3.5 ATR (stop 12.71 %) — p(stop avant cible) 0.196 [0.16 ; 0.24], R/R 0.695, perte reelle 12.778 % (gap inclus), EV 0.0199 % — **REFUSE**
      - refuse : R/R 0.70 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 12.98 % > budget 12.00 %
   - ⚪ atr_grid a 4.0 ATR (stop 14.525 %) — p(stop avant cible) 0.1189 [0.09 ; 0.16], R/R 0.61, perte reelle 14.56 % (gap inclus), EV 0.2097 % — **REFUSE**
      - refuse : R/R 0.61 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 14.61 % > budget 12.00 %
   - ⚪ atr_grid a 4.5 ATR (stop 16.341 %) — p(stop avant cible) 0.0629 [0.04 ; 0.09], R/R 0.542, perte reelle 16.375 % (gap inclus), EV 0.2673 % — **REFUSE**
      - refuse : R/R 0.54 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.38 % > budget 12.00 %
   - ⚪ grid_snapped a 4.82 ATR (stop 18.607 %) — p(stop avant cible) 0.0285 [0.01 ; 0.05], R/R 0.474, perte reelle 18.75 % (gap inclus), EV 0.3293 % — **REFUSE**
      - refuse : R/R 0.47 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 17.49 % > budget 12.00 %
   - ⚪ atr_grid a 6.0 ATR (stop 21.788 %) — p(stop avant cible) 0.0073 [0.00 ; 0.02], R/R 0.406, perte reelle 21.903 % (gap inclus), EV 0.4284 % — **REFUSE**
      - refuse : R/R 0.41 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.84 % > budget 12.00 %
   - ⚪ atr_grid a 6.5 ATR (stop 23.604 %) — p(stop avant cible) 0.0056 [0.00 ; 0.02], R/R 0.375, perte reelle 23.664 % (gap inclus), EV 0.4341 % — **REFUSE**
      - refuse : R/R 0.38 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.86 % > budget 12.00 %
   - ⚪ atr_grid a 7.0 ATR (stop 25.419 %) — p(stop avant cible) 0.0051 [0.00 ; 0.02], R/R 0.349, perte reelle 25.419 % (gap inclus), EV 0.438 % — **REFUSE**
      - refuse : R/R 0.35 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.94 % > budget 12.00 %
   - ⚪ atr_grid a 7.5 ATR (stop 27.235 %) — p(stop avant cible) 0.0043 [0.00 ; 0.02], R/R 0.325, perte reelle 27.307 % (gap inclus), EV 0.4366 % — **REFUSE**
      - refuse : R/R 0.33 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 17.01 % > budget 12.00 %
   - ⚪ atr_grid a 8.0 ATR (stop 29.051 %) — p(stop avant cible) 0.003 [0.00 ; 0.01], R/R 0.305, perte reelle 29.132 % (gap inclus), EV 0.4366 % — **REFUSE**
      - refuse : R/R 0.30 < plancher 3.00 (mesure vs SPOT, gap inclus)
      - refuse : CVaR 95 % 16.97 % > budget 12.00 %
- ⚠ **Un ancrage marque `faible` est un support DETECTE a moins de 1 ATR du spot : mesure a 51 % de casse (pile ou face, IC clusterise [0,474 ; 0,545]) contre ~35 % au-dela. Il est GARDE comme candidat, jamais refuse en silence — mais si c est le seul disponible, la ligne n est pas ancrable et le levier redevient la TAILLE.**
- ⚠ `anchor_quality: non mesure` ne veut PAS dire mauvais : la mesure porte sur les supports DETECTES, pas sur un multiple d ATR ni sur un bas de canal.


## Distances ATR x horizon — p(touche) a 1 / 5 / 20 seances

- Reference : spot 270.92, ATR14 9.838 (3.631 % du cours). **Les prix ci-dessous sont ancres sur ce spot de cloture : les REANCRER sur le prix vivant avant de poser.**
- **Horizon = consigne operateur.** intraday -> 1 seance ; SANS PRECISION -> swing, 5 seances ; positionnel/long -> 20.
- **Bornes appliquees d'office par le calculateur** : aucune tranche touchee plus de **45.0 %** du temps a l'horizon retenu ; aucune sous le **bruit journalier** du titre (0.386 ATR = 1.402 % du cours, soit l'excursion adverse mediane d'une seance) ; deux tranches jamais separees par moins que ce bruit. Ce sont des DEFAUTS DU MODULE : ils cedent avant toute consigne, et le rapport le dit.

| distance | % du cours | prix (spot ref) | p(touche) 1s | p(touche) 2s | p(touche) 3s | p(touche) 5s | p(touche) 10s | p(touche) 20s |
|---|---|---|---|---|---|---|---|---|
| 0.05 ATR | 0.182 % | 270.4281 | 91.44 % | 94.39 % | 95.4 % | 96.52 % | 97.53 % | 98.13 % |
| 0.1 ATR | 0.363 % | 269.9362 | 85.32 % | 90.31 % | 92.34 % | 93.96 % | 95.68 % | 96.99 % |
| 0.15 ATR | 0.545 % | 269.4443 | 78.7 % | 86.12 % | 88.36 % | 90.69 % | 93.93 % | 95.74 % |
| 0.2 ATR | 0.726 % | 268.9524 | 71.87 % | 80.92 % | 84.17 % | 87.0 % | 91.56 % | 94.49 % |
| 0.25 ATR | 0.908 % | 268.4605 | 64.93 % | 75.31 % | 79.26 % | 83.32 % | 88.89 % | 92.62 % |
| 0.35 ATR | 1.271 % | 267.4767 | 53.62 % | 66.12 % | 71.6 % | 77.18 % | 84.67 % | 89.29 % |
| 0.5 ATR | 1.816 % | 266.001 | 38.63 % | 53.06 % | 59.75 % | 66.63 % | 77.88 % | 83.89 % |
| 0.75 ATR | 2.723 % | 263.5415 | 20.08 % | 36.84 % | 45.66 % | 53.94 % | 67.9 % | 77.34 % |
| 1.0 ATR | 3.631 % | 261.082 | 10.91 % | 23.88 % | 33.61 % | 44.01 % | 59.05 % | 71.1 % |
| 1.25 ATR | 4.539 % | 258.6225 | 5.5 % | 15.92 % | 24.31 % | 36.03 % | 52.67 % | 65.07 % |
| 1.5 ATR | 5.447 % | 256.163 | 2.65 % | 10.51 % | 17.36 % | 29.07 % | 45.47 % | 58.84 % |
| 2.0 ATR | 7.263 % | 251.244 | 0.82 % | 4.29 % | 9.09 % | 17.81 % | 31.89 % | 46.67 % |
| 2.5 ATR | 9.078 % | 246.325 | 0.41 % | 2.14 % | 4.6 % | 10.95 % | 21.71 % | 36.9 % |
| 3.0 ATR | 10.894 % | 241.406 | 0.0 % | 1.02 % | 2.66 % | 6.55 % | 15.12 % | 28.59 % |
| 4.0 ATR | 14.525 % | 231.568 | 0.0 % | 0.2 % | 0.82 % | 2.56 % | 6.69 % | 13.83 % |
| 6.0 ATR | 21.788 % | 211.892 | 0.0 % | 0.0 % | 0.0 % | 0.0 % | 0.72 % | 2.6 % |

**A quelle distance poser pour n'etre sorti que p % du temps** (lecture INVERSE — c'est elle qui sert a arbitrer) :

| horizon | p=75 % | p=50 % | p=45 % | p=33 % | p=25 % | p=20 % | p=10 % | p=5 % |
|---|---|---|---|---|---|---|---|---|
| **1 s.** | 0.18 ATR | 0.39 ATR | 0.44 ATR | 0.58 ATR | 0.68 ATR | 0.75 ATR | 1.04 ATR | 1.29 ATR |
| **2 s.** | 0.25 ATR | 0.55 ATR | 0.62 ATR | 0.82 ATR | 0.98 ATR | 1.12 ATR | 1.54 ATR | 1.94 ATR |
| **3 s.** | 0.31 ATR | 0.67 ATR | 0.76 ATR | 1.02 ATR | 1.23 ATR | 1.41 ATR | 1.95 ATR | 2.46 ATR |
| **5 s.** | 0.38 ATR | 0.85 ATR | 0.97 ATR | 1.36 ATR | 1.68 ATR | 1.90 ATR | 2.61 ATR | 3.39 ATR |
| **10 s.** | 0.57 ATR | 1.34 ATR | 1.52 ATR | 1.96 ATR | 2.34 ATR | 2.63 ATR | 3.61 ATR | 4.57 ATR |
| **20 s.** | 0.84 ATR | 1.86 ATR | 2.08 ATR | 2.73 ATR | 3.24 ATR | 3.58 ATR | 4.68 ATR | 5.57 ATR |

**Distance optimale par horizon** (plage utile mesuree, puis meilleur point unique de cette plage) :
- **1 seance(s)** : plage utile 0.436–0.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.5 ATR (1.816 %, prix 266.0001), p(touche) 38.63 % (en stress 81.82 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 54.8 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **2 seance(s)** : plage utile 0.624–0.75 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 0.75 ATR (2.723 %, prix 263.5429), p(touche) 36.84 % (en stress 88.78 %)  ⚠ **SOLUTION DE COIN** — l'optimum est sur une borne, l'objectif est monotone : ce n'est PAS un arbitrage. Trancher avec la lecture inverse ci-dessus.  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 31.0 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **3 seance(s)** : plage utile 0.764–1.25 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (3.631 %, prix 261.0829), p(touche) 33.61 % (en stress 95.92 %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 28.1 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **5 seance(s)** : plage utile 0.975–2.0 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 1.0 ATR (3.631 %, prix 261.0829), p(touche) 44.01 % (en stress 96.94 %)  ⚠ **OPTIMUM NON IDENTIFIE** — au bootstrap par blocs, le vainqueur ne gagne que 54.8 % des re-echantillons : le rendement ne distingue pas les distances de cette zone. Trancher par la tolerance de sortie ou par un niveau structurel ne coute donc rien.
- **10 seance(s)** : plage utile 1.517–2.5 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 2.0 ATR (7.263 %, prix 251.2431), p(touche) 31.89 % (en stress 96.94 %)  ✅ optimum identifie (78.8 % des re-echantillons)
- **20 seance(s)** : plage utile 2.085–3.0 ATR _(borne basse : tolerance de sortie par defaut (45 %))_ — optimum 2.5 ATR (9.078 %, prix 246.3259), p(touche) 36.9 % (en stress 95.88 %)  ✅ optimum identifie (87.9 % des re-echantillons)

- p(touche) = part des fenetres de N seances ou le prix est venu chercher un stop pose a cette distance SOUS le prix d'entree de la fenetre. Mesure sur les barres reelles du titre, pas modelisee.

- **Ce que la mesure permet** : CE QUE LA MESURE PERMET, ET CE QU'ELLE NE PERMET PAS. Un bootstrap par blocs (800 re-echantillons, blocs de 20 seances) demande si l'optimum de croissance survit au re-echantillonnage. Resultat du 26/08 : A 1 SEANCE, NON — sur RHM le vainqueur ne gagne que 45,8 % des re-echantillons, sur MSTR 31,6 %. Il n'existe donc PAS d'arbitrage purement calculatoire de la distance intraday : le rendement ne distingue pas les distances proches. C'est un resultat, pas une lacune — il dit que d'autres criteres (tolerance de sortie via `inverse_by_horizon`, niveau structurel, marge) peuvent trancher SANS RIEN COUTER en rendement mesure. A 5 et 20 seances sur RHM l'optimum EST identifie, et il est au maximum de la grille : le rendement pur veut le stop le plus large, et ce qui l'en empeche est le PORTEFEUILLE (cash rendu, marge), pas la ligne.
- **Comment choisir** : LE CHOIX DE LA DISTANCE EST UN ARBITRAGE, PAS UNE LECTURE. 1) L'horizon vient de la consigne. 2) Fixer une TOLERANCE DE SORTIE — combien de fois sur dix accepte-t-on d'etre stoppe a cet horizon ? 3) Lire `inverse_by_horizon[<H>].p<XX>` : c'est la distance qui realise cette tolerance SUR CE TITRE. 4) Croiser avec la plage utile (`optimal_by_horizon[<H>].range_atr`) et avec `ordinary_pct`, qui dit ce que la distance rapporte. 5) Si `best_is_corner` est vrai, ne PAS citer `best_atr` comme un optimum : l'objectif est monotone, il n'y a pas de point interieur, et c'est la tolerance qui doit trancher. 6) Annoncer la distance retenue AVEC sa p(touche) : c'est le seul chiffre qui permet a l'operateur de contester le choix.


## Edge, scénarios & sizing

- EV/risk : -0.015 | EV/share : $-0.168 | p_fill : —
- P(cible avant stop) _(first-passage MC, la proba OCO)_ : T1 19 % | T2 10 % | T3 4 %
- Kelly (position) : f* 0.0 | ¼-Kelly 0.0 _(fraction du capital ; ¼-Kelly recommandé ; Kelly ≤ 0 ⇒ mise optimale nulle ⇒ Pass, même si l'EV blended scale-out reste marginalement positive)_
- Calibration des probas : _first-passage empirique daily (historique réel, n≈214) · non recalibrée track-record (n=0)_
- Régime probabiliste (posterior HMM, swing) : bull 12.9 | bear 5.1 | side 82.0  _(probas d'ÉTAT de régime, bornées [5,85]% ; ≠ Monte-Carlo de l'EV ci-dessus)_
- Sizing : notional réel 511.0 (= 2 part(s) × prix) · cible 608.0


## Microstructure intraday (5 s réel · 125 séances)

- **First-passage & EV RÉELS par horizon** _(vérité terrain 5 s, **pondérés par récence** demi-vie ≈60.0 séances → régime des ~2-3 dernières semaines dominant ; entrée au DIP ; n_eff = échantillon effectif ; à comparer à l'EV GBM — le GBM tend à sur-estimer)_ :
  - **intraday** (entrée dip −3.63% → cible +4.559% / stop −8.0%, p_fill 17%, n_eff≈16.9) : P(cible|rempli) **0%** · **EV/risk -0.013** (×p_fill ; si rempli -0.63% du capital)
  - **swing** : indisponible (échantillon insuffisant (n=9, n_eff=9))
  - **deep** : indisponible (échantillon insuffisant (n=9, n_eff=9))
- Courbe de touche réelle (high atteint, en séance) : +0.5%→79% · +1.0%→62% · +2.0%→34% · +3.0%→18% · +5.0%→4% · +8.0%→0%
- Range intraday médian 3.36% (p90 5.65%) · excursion haute méd. +1.38% / basse méd. −1.56%
- Profil de vol intra : ouverture 2.53% vs midi 0.658% vs clôture 0.771% _(ouverture ~3.8× plus volatile → privilégier/éviter selon le setup)_
- **Asset Behavior Profiler** (160 séances, frais pipeline) : **choppy-dominant (trend-following risqué)** _(jours choppy 83% · range 15% · trend ↑1%/↓0% ; spike-down 52% · recovery-V 16%)_
- **Régime intraday** : **chop** _(efficiency 0.135 ; neutre — autocorr 0.005)_ ; drift intra méd. -0.554% ; recovery-V 16%
- **σ réalisé intraday** 2.532% (sans gap overnight) — le MC l'utilise pour l'horizon intraday (le σ daily, plus élevé, surestimait les touches)
- Opening range (30min) : cassure haut 56% / bas 59% / whipsaw 21%
- POC intraday (dernière séance, temps-au-prix) : 253.5534 (VA 252.1149–254.9919 ; dernier close 253.44)


## 🎣 PRE-OUVERTURE FISHING — playbook début de séance (5 s)

_À appliquer au réveil ~30 min avant l'open US : où poser des limit/trailing buy AVANT l'ouverture (réf. = close de la veille), avec proba de remplissage et de rebond. Vérité terrain 5 s, pondérée récence._
- **▶ Plan recommandé** : achat **−4.0%** sous le close veille · fill 15% · rebond 34% · **stop −2.58%** sous le fill (sous le bruit) · cible +0.8% · R/R 0.31 (high win-rate)
- Gaps overnight (n=159) : méd. 0.54% · baisse 37% (gap-down >1% 11% · >2% 4%)
- Excursion ouverture 5min (n=160) : bas méd −0.72% (p90 −1.8%) · haut méd +0.66% · range méd 1.52%
- Excursion ouverture 15min (n=160) : bas méd −0.97% (p90 −2.69%) · haut méd +0.84% · range méd 2.02%
- Excursion ouverture 30min (n=160) : bas méd −1.06% (p90 −3.19%) · haut méd +0.92% · range méd 2.31%
- Excursion ouverture 60min (n=160) : bas méd −1.18% (p90 −3.97%) · haut méd +1.01% · range méd 2.73%
- **Niveaux d'achat fishing** (limit buy à −L% sous le close veille 253.0638 ; rebond = P(prix +1.0% après fill, déclenche un réveil de gestion)) :
   - −0.5% : fill 30min 54% · séance 66% (98/159) · gap 26% · délai 0.0min · rebond 43% (44/98) (MFE +0.93%)
   - −1.0% : fill 30min 45% · séance 56% (83/159) · gap 11% · délai 2.1min · rebond 53% (38/83) (MFE +1.02%)
   - −1.5% : fill 30min 37% · séance 50% (71/159) · gap 6% · délai 5.1min · rebond 47% (33/71) (MFE +0.95%)
   - −2.0% : fill 30min 25% · séance 38% (56/159) · gap 4% · délai 11.6min · rebond 53% (29/56) (MFE +1.04%)
   - −3.0% : fill 30min 13% · séance 21% (30/159) · gap 2% · délai 15.6min · rebond 44% (12/30) (MFE +0.9%)
   - −4.0% : fill 30min 9% · séance 15% (21/159) · gap 0% · délai 21.7min · rebond 34% (9/21) (MFE +0.8%)
   - −5.0% : fill 30min 3% · séance 9% (12/159) · gap 0% · délai 61.7min · rebond 24% (5/12) (MFE +0.6%)
- **Stop « survie au bruit »** (creux NORMAL d'une trajectoire pourtant gagnante → ne jamais couper au-dessus) :
   - capter +1.0% : creux à tolérer méd −0.3% (p90 −1.42%) → stop au-delà de −0.98% (survit 80% du bruit)
   - capter +2.0% : creux à tolérer méd −0.53% (p90 −1.41%) → stop au-delà de −1.07% (survit 80% du bruit)
   - capter +3.0% : creux à tolérer méd −0.53% (p90 −1.48%) → stop au-delà de −1.05% (survit 80% du bruit)
- Zig-zag intra-séance (seuil 0.5% · n=471 jambes) : jambe baissière méd −1.09% (p90 −2.58%) · ~7.0 jambes/séance
- **Fishing selon l'ouverture** (tu vois le gap au pré-open ; comptes bruts entre parenthèses) :
   - **gap-down** (41 séances) :
      · −1.0% : fill 95% (38/41) · rebond 54% (19/38)
      · −2.0% : fill 72% (29/41) · rebond 52% (16/29)
      · −3.0% : fill 45% (18/41) · rebond 28% (5/18)
      · −4.0% : fill 44% (17/41) · rebond 34% (7/17)
      · −5.0% : fill 26% (10/41) · rebond 25% (4/10)
   - **flat** (20 séances) :
      · −1.0% : fill 52% (12/20) · rebond 68% (5/12)
      · −2.0% : fill 40% (11/20) · rebond 59% (6/11)
      · −3.0% : fill 12% (4/20) · rebond 51% (2/4)
      · −4.0% : fill 6% (2/20) · rebond 0% (0/2)
      · −5.0% : fill 3% (1/20) · rebond 0% (0/1)
   - **gap-up** (98 séances) :
      · −1.0% : fill 34% (33/98) · rebond 47% (14/33)
      · −2.0% : fill 18% (16/98) · rebond 52% (7/16)
      · −3.0% : fill 9% (8/98) · rebond 88% (5/8)
      · −4.0% : fill 1% (2/98) · rebond 100% (2/2)
      · −5.0% : fill 0% (1/98) · rebond 100% (1/1)
- **P(clôture VERTE) selon le drive 15min** (n=160) : 42% en base · 62% si les 15 1res min sont vertes (80 cas) · 27% si rouges (80 cas) — même proba, 3 conditions (l'écart = pouvoir prédictif)
- **Fenêtre du début la PLUS prédictive** (balayage 5min→234min, n=160) : COUDE à **39min** → P(séance verte=clôture>ouverture) 80% si début vert vs 16% si rouge (base 42% · écart 64 pts) ; prédictivité sature ensuite (plafond brut 226min ~trivial proche clôture)
- **GESTION si rempli & vert au coude** (cond. vert au coude, n=73) : tient le vert **80%** · continue >prix actuel 46% ; creux résiduel méd -1.18% (q20 -2.14%) → **SL/trailing à −2.14%** sous le prix (survit 80% du bruit) ; potentiel restant MFE méd +1.2% / q75 +2.04% → **scale +1.2% / runner +2.04%**, sortie à la clôture
  - **si ROUGE au coude** (n=87) : edge inversé — récupère vert seulement **16%** (continue à baisser 56%) → **RÉDUIRE ~84%** de la position, garder un petit runner (≈ taille des odds de récup.) à **stop large −2.3%** (au-delà de la MAE q10 -2.3%), cible rebond +0.93% ; ne PAS se contenter de serrer le SL (balayé sur le bruit)
- Bandes d'excursion forward depuis l'open (QUANTILES, pas des probas : 90% des séances entre q05 et q95) :
   - 30min (n=160) : retour [-3.44% .. +2.01%] · haut q95 +3.41% · bas q05 -3.51%
   - 60min (n=160) : retour [-3.66% .. +2.94%] · haut q95 +3.74% · bas q05 -4.68%
   - 2h (n=160) : retour [-3.81% .. +3.8%] · haut q95 +4.14% · bas q05 -5.27%
   - 4h (n=160) : retour [-4.48% .. +3.64%] · haut q95 +4.31% · bas q05 -5.39%
   - 6h (n=160) : retour [-4.7% .. +3.8%] · haut q95 +4.82% · bas q05 -5.75%
   - session (n=160) : retour [-4.6% .. +3.49%] · haut q95 +4.82% · bas q05 -5.87%


## 🚀 RIDER DE JOUR DE TENDANCE — playbook climb / autoloop (5 s, conditionné trend-up)

_Symétrique du fishing : quand l'actif imprime un JOUR DE HAUSSE PROPRE, on CHEVAUCHE la tendance (climb = monte TP+SL de concert ; autoloop = ré-entrée sur les replis qui rebondissent) au lieu de scalper le retour à la moyenne. Stats sur séances trend-up uniquement, pondérées récence. Observe-only._
- **Éligibilité** : 6.2% des séances sont trend-up (mild 4.4% / strong 1.9%) · base = 10 séances trend-up (n_eff 7.4)
- **ARMER** : fenêtre la + prédictive = **90 min** → P(reste trend-up à la clôture) **32%**. Lecture précoce 30 min : signature présente → 14% vs absente 3% (base 6%)
- **RIDER — replis (autoloop)** : profondeur médiane 1.11% (p75 1.79% / p90 2.39%) · ~1.0 replis/séance, durée méd 169.74 min. P(nouveau plus-haut après repli) :
   - −0.5% → **68%** (reprise méd 29.55 min, n=17)
   - −1.0% → **67%** (reprise méd 182.65 min, n=9)
   - −1.5% → **45%** (reprise méd None min, n=3)
- **RIDER — climb (trail + cibles)** : trail **−2.39%** (p90, défaut prudent ; serré/agressif −1.79%) ; extension open→close méd +3.62% (q75 +4.52% / q95 +6.21%), MFE méd +4.59% / q90 +5.86%
   - Échelle scale-out : +4.59% (33%) / +5.3% (33%) / +5.86% (34%)
- **DÉSARMER** : repli > **−2.39%** depuis le plus-haut = décay → P(retournement) **100%** (préavis méd 280.0 min, n=1) → CLIMB_STOP/AUTOLOOP_STOP. Blow-off > +5.86% : P(retournement après) 0% (mèche méd 0.23%)
- **CONTEXTE** : la dernière heure tient les gains 96% du temps (retour médian dernière heure +0.49%)


## Timing d'entrée (observe-only)

- **Verdict timing** : neutre
- Proximité zone : 0.75/2 | R/R T1 : 0.5 | extension : normal
_Le timing n'entre PAS dans le score de santé : un actif sain peut afficher un timing d'entrée défavorable (et inversement)._


## Positioning & factor

**Factor** : R² 0.73 · part idiosyncratique 0.27
**Short/Insider** : SI —% | insider — | verdict neutral
**Options** : bullish


## Event risk & invalidation

**Gate event par horizon** _(gel = ne pas ouvrir un plan qui couvrirait l'event)_ :
- **intraday** : 🟢 LIVE
- **swing** : 🟢 LIVE
- **deep** : 🟢 LIVE


## Indicateurs (résumé)

- **RSI** : 65.5  _(momentum haussier)_
- **ADX** : 16.2  _(pas de tendance nette)_
- **MACD** : hist 2.81  _(pas de croisement recent)_
- **BB** : %B 0.66 · largeur 28.9%
- **ATR** : 9.84 (20.0e pct 1a)  _(volatilite basse)_
- **OBV/CMF** : OBV rising · CMF 0.124  _(accumulation)_
- **Vol ratio** : 0.53  _(volume atone)_
- **Choppiness** : 32.7  _(marche directionnel)_
- **MA** : MA20 258.84 · MA50 258.04 · MA200 271.37  _(prix > MA20)_
- **Dist MA** : MA20 +4.7% · MA50 +5.0% · MA200 -0.2%


---

_Bulletin compact généré depuis `<TICKER>_report_data.json` (867061 bytes source)._  
_Sans overlay Claude — fallback narratif pipeline baseline (à reviser pour enrichissement)._
