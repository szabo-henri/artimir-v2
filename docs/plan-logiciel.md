# Plan logiciel d'Artimir

Document de référence complet : https://claude.ai/artifact/SFmFv17vhV2C56XQeZ4a68

## Les thèmes, par priorité

| # | Thème | Priorité |
|---|---|---|
| 1 | Fondations (dépôt, configuration de la borne, lancement automatique) | P0 |
| 2 | Moteur de session (attente, accueil, parcours, fin, retour à l'attente) | P0 |
| 3 | Écrans | P0 |
| 4 | Vision et gestes de la main | P0 |
| 5 | Contenus des 5 œuvres | P0 |
| 6 | Chat avec le guide IA | P0 |
| 7 | Voix et accessibilité | P1 |
| 8 | Mascotte | P1 |
| 9 | Matériel : liaison avec le vérin et le socle (avec Abdul) | P1 |
| 10 | Souvenir QR / NFC | P2 |
| T | Transversal : tests, fiabilité, données | Tout le long |

## L'ordre de travail

1. Squelette complet utilisable **à la souris**.
2. Remplacer la souris par **les gestes**.
3. **Une œuvre** complète avec le chat IA.
4. Les **5 œuvres** : c'est la version minimale (P0).
5. Ensuite P1, puis P2.

## Pistes techniques (pas encore validées)

- Raspberry Pi 5, page web plein écran (Chromium en mode kiosque) + Python pour la caméra (MediaPipe), reliés en WebSocket.
- Un petit serveur IA séparé qui garde la clé API, la borne ne la connaît jamais.

Quand c'est validé, écrire la décision dans `docs/decisions/`.
