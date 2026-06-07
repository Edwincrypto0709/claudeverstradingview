# Projet Trading FVG/SMC — Contexte complet (pour reprise multi-machines)

> But de ce fichier : pouvoir **reprendre le projet sur n'importe quel PC** après un `git clone`.
> Symbole : **BINANCE:BTCUSDT** · Layout TradingView : `chart/gh8KVI9o/` (dessins sauvegardés dans le cloud TradingView).
> Dernière mise à jour : 2026-06-07.

---

## 0) Reprise rapide sur une nouvelle machine
1. `git clone https://github.com/kaspertrading/claudeverstradingview.git`
2. `cd claudeverstradingview && npm install`
3. Lancer TradingView Desktop avec le CDP (voir §6).
4. Enregistrer le serveur MCP dans Claude (voir §6).
5. Se connecter au **même compte TradingView** → le chart `gh8KVI9o` et tous les dessins reviennent.
6. Dire à Claude : « lis `strategies/PROJET_TRADING_CONTEXT.md` et reprends le projet trading ».

---

## 1) ⛔ RÈGLE ABSOLUE — valeurs exactes
**JAMAIS chiffrer un niveau depuis un screenshot** (erreur OTE du 2026-06-05 : estimée 59–61k au lieu de 62 548–63 300).
Un screenshot sert seulement à voir structure/couleurs. Pour un prix exact, TOUJOURS lire la donnée :
- `draw_get_properties(entity_id)` → coordonnées exactes des tracés de l'utilisateur.
- `data_get_pine_boxes` / `data_get_pine_lines` (study_filter) → zones/niveaux des indicateurs.
- `quote_get` / `data_get_ohlcv` → prix/OHLC exacts.
Être perfectionniste, méticuleux. Pas de décision « à l'arrache ».

## 2) Niveaux EXACTS vérifiés (via draw_get_properties, 2026-06-07) — source de vérité
Lignes horizontales :
- **69 067,76** (rouge) = résistance weekly
- **61 435,26** (vert) = support weekly (cassé → fait office de résistance)
- **60 000** (violet)

Rectangles S/R (violet) :
- **65 774,33 – 66 500** = « support 66 200 » → flip support→résistance (POI short)
- **71 419,98 – 72 026,09** = « résistance 71 600 »

**Zone OTE H4 : 62 550,12 – 63 316,59**

FVG (rouge) : 63 978–64 092,49 · 64 428–66 193 · 67 617,44–70 686,68 · 69 521–70 651 (H12) · 71 408,9–73 400 · 74 092–74 289,6 (weekly) · 74 590,77–75 677,97 · 76 162,75–76 914,25

Liquidité (jaune, projetée à droite) : 61 547,54–62 570,95 · 64 778,93–65 856,08 · 67 379,61–68 500

Cibles liquidité (sell-side, tracées par Claude, rouge pointillé) : **59 131** · **57 960**

## 3) Biais courant (2026-06-07, prix ~60 556)
Fort downtrend confirmé sur Daily/Weekly/H4 :
- Weekly : bougie −18 %, breakdown ; prix très sous SMA50 W (~74 800).
- Daily : cassure d'une grande trendline ascendante + sous SMA50 D (~67 670, dans le POI short).
- H4 : prix scotché sous SMA50 H4 ; EMA Ribbon éventé vers le bas.
- RSI : Daily ~15 (extrême survendu), H4 ~28, **aucune divergence** → survendu ≠ achat.
- Volume : climax vendeur sur la chute, rebonds à volume faible (pas de demande).
**→ On VEND les rebonds. Cible = liquidité sous 59 131.**

## 4) Plan de trade SHORT (chiffré, basé sur niveaux exacts)
Déclencheur obligatoire pour tous : prix DANS la zone **+ rejet confirmé** (bougie de rejet H4 ou CHoCH baissier H1). Jamais de short au simple contact.

| Setup | Entrée (réf) | SL | TP1 / TP2 / TP3 | RR |
|---|---|---|---|---|
| **🅰️ Premium 65 774–66 500** | 66 137 | 66 950 (risque 813 / 1,23 %) | 61 435 / 60 000 / 59 131 | 5,8 / 7,5 / 8,6 |
| **🅱️ OTE H4 62 550–63 317** ⭐ | 62 933 | 64 150 (risque 1 217 / 1,93 %) | 60 000 / 59 131 / 57 960 | 2,4 / 3,1 / 4,1 |
| **🅲 Retest weekly 61 435** | 61 700 | 62 700 (risque 1 000 / 1,62 %) | 60 000 / 59 131 / 57 960 | 1,7 / 2,6 / 3,7 |

- Variante 🅱️ SL serré au-dessus de l'OTE (63 450, risque 517 / 0,82 %) → RR 5,7 / 7,4 / 9,6.
- Gestion : partiel à **1,5R**, laisser courir le reste vers la liquidité.
- **Invalidation globale : clôture H4/Daily > 66 500** → biais baissier annulé.
- Priorité : 🅱️ scénario de base, 🅰️ si gros rebond, 🅲 pour les réactifs.

## 5) Routine d'analyse multi-TF (à refaire à chaque session)
1. **RSI / divergence** (H4 + Daily) → un rebond se prépare-t-il ?
2. **Zoom serré** (H1/H4) → structure fine du point d'entrée.
3. **EMA Ribbon** (entity `javBZr`, déjà sur le chart) → dynamique de tendance.
4. **Volume / Volume Profile** → où est la vraie liquidité.
5. **Dessiner le plan** (zones short, OTE, cible liquidité) + alertes.
Méthode : naviguer entre les TF, ajouter UN indicateur à la fois, lire les valeurs EXACTES.

## 6) Lancement TradingView + MCP

### macOS
- `./scripts/launch_tv_debug_mac.sh` — MAIS bug connu : le script lance en `&` puis sort (l'app est tuée). Plus fiable : `pkill -9 -f "TradingView"` (attendre 3s), puis lancer le binaire en tâche de fond :
  `/Applications/TradingView.app/Contents/MacOS/TradingView --remote-debugging-port=9222 --user-data-dir="$HOME/Library/Application Support/TradingView"`

### Windows
- `scripts\launch_tv_debug.bat` (ou `.vbs`). Même piège single-instance : si une instance tourne déjà SANS le flag, le port 9222 n'écoute pas → fermer TOUTES les instances TradingView d'abord, puis relancer.
- Vérifier : ouvrir `http://127.0.0.1:9222/json/version` dans un navigateur → doit répondre.

### Enregistrer le serveur MCP dans Claude
- Commande (chemin à adapter à l'OS) : serveur = `src/server.js` (78 outils). Ex. config MCP :
  ```json
  { "mcpServers": { "claudeverstradingview": {
      "command": "node",
      "args": ["C:\\Users\\<TON_USER>\\claudeverstradingview\\src\\server.js"] } } }
  ```
- Vérifier la connexion : outil `tv_health_check`.

## 7) Stratégie Pine
Fichier : `strategies/fvg_reversal.pine` (stratégie FVG : entrée sur retournement dans le FVG, SL 1ère bougie, TP 1.5R, fenêtre de validité 3 bougies, exclusion gaps overnight). À backtester dans TradingView (Strategy Tester).
