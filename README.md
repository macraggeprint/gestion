# Gestion Casino 3D

Jeu de gestion de type **tycoon** en **3D isométrique** (Three.js) : vous dirigez un casino, les clients (PNJ) jouent de l'**argent virtuel**, sans aucun argent réel.

## Le concept

- Placez des machines sur une grille : machines à sous 🎰, pince à peluches 🧸, gratte-gratte 🎟️, bar 🍸, poker 🃏, roulette 🎡
- Décorez : palmiers 🌴, lampes 💡, statues dorées 🗿, vigile 🕴️ (anti-vol)
- Améliorez, tournez ou vendez vos machines ; cycle jour/nuit, satisfaction, objectifs, niveaux avec déblocages
- **Probabilités de gain des PNJ affichées honnêtement** : slots RTP 80 %, gratte-gratte RTP 54 %, roulette RTP 94,7 %, pince 1 peluche / 10 parties, poker gain PNJ 30 %

## Technique

- **Three.js r128** (CDN) : rendu WebGL avec matériaux PBR, lumières et textures procédurales (moquette, panneaux, roulette)
- **Renderer logiciel de secours** inclus si WebGL est indisponible (projection isométrique, tri des profondeurs, ombrage lambert)
- Fichier unique `index.html` : ouvrez-le dans un navigateur avec une connexion Internet
- Sauvegarde automatique en `localStorage`, sons WebAudio, tactile + souris (glisser, pincer, molette)
